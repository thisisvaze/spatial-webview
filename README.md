# Spatial WebView

![A controller pointing at Wikipedia's Rings of Saturn article in a floating web panel above a desk](Documentation~/web-panel.jpg)

<sub>Scene mockup with “[Rings of Saturn](https://en.wikipedia.org/wiki/Rings_of_Saturn)” by Wikipedia contributors ([CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/)).</sub>

A free, [MIT-licensed](LICENSE.md) web panel for Unity XR. I use it in CuriosityXR to show diagrams and play videos beside 3D models. It uses Android's built-in WebView, so there's no browser engine to bundle with your app.

Point at the handle below the page to bring up the controls. If you're reading an article, switch on Reader mode to hide the navigation and sidebars.

## Add a panel

1. In a Unity 6 XR project targeting Android, open **Package Manager** and choose **Add package from git URL**. Paste `https://github.com/thisisvaze/spatial-webview.git`.
2. Choose **GameObject → XR → Spatial WebView** and set **Initial Url** in the Inspector.
3. Build to your headset to see the live page. Play Mode shows a preview with an **Open in Browser** button.

<details>
<summary>Package dependencies</summary>

The v0.1.0 runtime assembly references Meta XR Core, OpenXR, XR Composition Layers, XR Hands and the Input System. If Unity reports a missing assembly in a fresh project, check those packages against the [runtime assembly definition](Runtime/SpatialWebView.Runtime.asmdef).

</details>

## Open content from C#

With a reference to the panel's `SpatialWebViewWindow` component:

```csharp
webView.OpenUrl("https://en.wikipedia.org/wiki/James_Webb_Space_Telescope", forceReaderMode: true);
```

Pass a YouTube link to `OpenUrl` to play a video. If you already have the article as HTML, call `webView.OpenReaderHtml(title, bodyHtml, baseUrl)` instead.

<details>
<summary>Send a message from the page to Unity</summary>

For a page you control, subscribe to `MessageReceived` in C#:

```csharp
webView.MessageReceived += json => Debug.Log(json);
```

Once the page has loaded on Android, its JavaScript can call:

```js
window.xrBrowserPost({ type: "chapterSelected", id: 3 });
```

To call into the page from Unity, use `webView.EvaluateJavaScriptAsync("document.title")`. Android returns the result as JSON.

</details>

<details>
<summary>Enable the Quest keyboard for text fields</summary>

Add this inside the `<manifest>` element in `Assets/Plugins/Android/AndroidManifest.xml`:

```xml
<uses-feature android:name="oculus.software.overlay_keyboard" android:required="false" />
```

</details>

## Headset support

On Quest with a Meta rig, the page draws to a compositor surface so your hands and other objects can appear in front of it. I've tested images, YouTube playback and page-to-Unity messages on Quest in CuriosityXR.

The package also has an OpenXR composition-layer path and a Unity texture fallback. I haven't verified those paths on other headsets yet.

Panel motion is based on [Oleg Frolov's XR prototypes](https://github.com/Volorf/xr-prototypes).
