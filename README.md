<p align="center"><img src="docs/img/banner.png" alt="Coverglow: your screen glows with the music you're playing"></p>

# Coverglow

Coverglow is a Windows app that lights up the edges of your screen in the colors of the album you're playing. It moves to the beat, shows animated lyrics, and lets the cover fill your whole screen.

**[Download the latest version](../../releases/latest)** for Windows 10 (version 1809 or later) or Windows 11, 64-bit.

## Install

1. On the download page, choose the zip named `Coverglow-` and a version number. The ones called "Source code" don't contain the app.
2. Right-click the zip, choose **Extract All**, and run `Coverglow.exe`. There's nothing to install.
3. Windows may show a blue warning, because the app isn't signed by a registered publisher. Choose **More info**, then **Run anyway**.
4. Play a song in the Spotify app. The glow starts by itself.

Coverglow stays in the system tray, by the clock. Press **F1** in the player for the user guide, which is also in the zip.

## What it does

- **Glow** on any of your displays, in the album's colors or your own. It can pulse with the beat, drift, breathe or stay still.
- **Lyrics** in 20 styles, in the player or floating over your desktop. Each display can have its own style, size and position.
- **Covers** in full screen, as they are or redrawn as dots, code, light bulbs or cross-stitch.
- **Player** with shuffle, volume and a progress bar you can drag, plus your Spotify playlists, search and queue.
- **YouTube** videos from your browser, if you turn it on.
- **Function keys** that turn the glow or the lyrics on and off from any app, on one display or all of them.
- **Your own background** for the player: a picture, GIF or video.

<p>
<img src="docs/img/a_notifications.webp" width="32%" alt="Lyrics arriving as phone notifications">
<img src="docs/img/a_web.webp" width="32%" alt="Lyrics strung along a spider's web">
<img src="docs/img/a_butter.webp" width="32%" alt="Short phrases with icons">
</p>

## What each part needs

| To use | You need |
|---|---|
| Glow, cover and playback buttons | The Spotify desktop app. No sign-in. |
| Lyrics | An internet connection, or your own `.lrc` files. Not every song has them. |
| Animated lyric styles | Microsoft's WebView2 Runtime, which Windows 11 and most Windows 10 PCs already have |
| Playlists, search and queue | Spotify Premium and a one-time setup, explained in the user guide |
| YouTube | A browser. Keep the video's tab in front when you start it, so Coverglow can recognize it. |

Games in exclusive full screen draw over the glow. Borderless and windowed full screen work.

## Privacy

- Your PC's sound is only used to find the beat. It's never saved or sent.
- Song details go to Apple's music search to find covers, and to [LRCLIB](https://lrclib.net) to find lyrics. You can turn off either one.
- With YouTube on, Coverglow reads your open windows' titles and the address of the YouTube tab on your PC, and loads the video's picture from YouTube.
- If you connect Spotify, your sign-in is stored encrypted on your PC.

Settings and an error log are in `%AppData%\Coverglow`.

## Build it yourself

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download). To run the tests:

```bash
dotnet test tests/Coverglow.Tests
```

To build the app into `dist`:

```bash
dotnet publish src/Coverglow -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o dist
```

To try it without music, run `Coverglow.exe --demo`.

| Folder | What's in it |
|---|---|
| `src/Coverglow.Core` | Colors, beat detection, lyrics and drawing |
| `src/Coverglow` | The Windows app, with the user guide and the lyric styles |
| `tests` | Automatic tests |
| `tools` | Scripts that make the change log and the website |
| `docs` | The website, made by `python3 tools/site.py` once the release zip is in `dist` |

## Earlier name

Coverglow was called Afterglow before version 2.23.0. Your settings carry over by themselves.

## License

Coverglow is under the [MIT License](LICENSE), © 2026 tngp31. The icons, fonts and libraries it includes keep their own licenses, listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Credits

- The animated lyric styles were first made for Wordlight, an earlier lyrics app by the same author, which is now part of Coverglow.
- Icons in the lyrics are from [Phosphor Icons](https://phosphoricons.com) (MIT).
- Fonts are under the SIL Open Font License. [List](src/Coverglow/Fonts/README.md)
- Sound capture uses [NAudio](https://github.com/naudio/NAudio) (MIT).
- The website’s demo plays a shortened “Skystrike” by [Hinkik](https://www.youtube.com/user/HinkikProductions), under [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/), not Coverglow’s MIT License. Music powered by [BreakingCopyright](https://breakingcopyright.com). The cover shown with it was made for the demo.
- Lyrics come from [LRCLIB](https://lrclib.net).

Coverglow was inspired by Lumn, and shares no code or artwork with it. The lyric styles were inspired by Verci. It's an independent app, not made or endorsed by Lumn, Verci, Spotify, YouTube, Apple or Microsoft.
