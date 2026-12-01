# 📺 IPTV World Bangla

**A checked playlist of 10 world news channels, plus a small player that runs in your browser.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

## ✨ Features

- 10 world news channels, each live-checked — every stream returned HTTP 200 and a real playlist.
- `index.html` — a small Bangla player: pick a channel from the list, watch it in the browser. It also has a search box to filter channels by name.
- `playlist_world.m3u8` — the playlist file, ready for VLC, MPV, or any IPTV app.

| Channel | Country |
|---|---|
| Al Jazeera English | Qatar |
| DW English | Germany |
| Euronews English | Europe |
| Sky News Arabia | UAE |
| NDTV 24x7 | India |
| Al Arabiya English | Saudi Arabia |
| TRT World | Türkiye |
| WION | India |
| NHK World-Japan | Japan |
| CNBC UK | UK |

## 📁 What's inside

| File | What it is |
|---|---|
| `playlist_world.m3u8` | The playlist: the 10 world news channels above, sourced from iptv-org's news category list. Each entry carries its channel id, logo and `News` group. |
| `index.html` | Browser player (Bangla UI) with the same 10 channels as clickable buttons and a search box; plays one channel at a time via hls.js. |
| `README.md` | This file. |

## 🚀 How to use

**In the browser:** open `index.html` and click a channel.

**In VLC:**

1. Media → Open File → select `playlist_world.m3u8` to load all 10 channels, or
2. Media → Open Network Stream → paste one stream URL from the playlist.

**Direct link:** load the playlist straight from its raw URL in any player that accepts a URL: `https://raw.githubusercontent.com/tunnabri-ops/iptv-world-bangla/main/playlist_world.m3u8`

```bash
# mpv
mpv playlist_world.m3u8
```

## ⚠️ Honest limits

- Streams belong to their broadcasters — a channel can change address or go offline at any time.
- Euronews redirects once (HTTP 302) — use a player that follows redirects (VLC and MPV do).
- One candidate stream was tested and dropped because it was unreachable, so it is not in this playlist.
- This repo covers world news only — for Bangladeshi channels, see [iptv-bangladesh](https://github.com/tunnabri-ops/iptv-bangladesh).

## 🇧🇩 বাংলা

**আইপিটিভি ওয়ার্ল্ড বাংলা — বিশ্ব সংবাদ চ্যানেলের যাচাই করা প্লেলিস্ট।**

- ১০টা বিশ্ব সংবাদ চ্যানেল, প্রতিটা লাইভ যাচাই করা
- ব্রাউজারে চালানোর জন্য ছোট প্লেয়ার (`index.html`)
- VLC/MPV বা যেকোনো IPTV অ্যাপে `playlist_world.m3u8` খুললেই চলবে

## 🔗 Related repos

Part of a small cluster of Bangla IPTV repos. The flagship/main playlist is **iptv-bangladesh** — use it as the main Bangladeshi list; this repo is its world-news companion.

- [iptv-bangladesh](https://github.com/tunnabri-ops/iptv-bangladesh) — **flagship / main playlist:** 11 free-to-air Bangladeshi channels in `playlist_bangladesh.m3u8`, plus a single-channel browser player.
- [awesome-iptv-bangla](https://github.com/tunnabri-ops/awesome-iptv-bangla) — curated, link-checked guide to Bangla IPTV resources (playlists, players, EPG tools), plus a 4-channel starter playlist (`bangla-starter.m3u`).
- [iptv-database-bangla](https://github.com/tunnabri-ops/iptv-database-bangla) — channel data only: 25 Bangladeshi channels in `channels-bangla.csv`, with a validator (`check-bangla.py`) and a JSON exporter (`export-json.py`). No stream URLs.
- [iptv-player-bangla](https://github.com/tunnabri-ops/iptv-player-bangla) — lightweight static web player: paste any single `.m3u8` link (for example, one from this playlist) and press Play.

> **Consolidation note:** use [iptv-bangladesh](https://github.com/tunnabri-ops/iptv-bangladesh) as the main playlist; the others in this cluster are mirrors/collections and tools around it.

## 📄 License

MIT — use it however you like.
