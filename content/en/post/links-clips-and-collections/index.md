---
title: "Paste a Link to a Video File or a Post — Plus Collections and a Library That Sorts Itself"
description: "The field on Webtor's home page now opens links: a web page with a torrent, a direct link to a video file, or a public post on X, TikTok, Twitch, Telegram and more — watch it in the browser, download it or keep it in Vault. Also new: your own collections, library sections and a Link Patreon button."
date: 2026-12-15T13:44:00+03:00
slug: "links-clips-and-collections"
series: "What's new"
translationKey: "links-clips-and-collections"
titleEmoji: ":link:"
---

The field on the home page used to take magnet links and .torrent files. Now it takes links too. And the library finally has some order: collections of your own, plus sections by source and by kind.

## Paste a Link, Not Only a Torrent

Paste any of these into the field on the [home page](https://webtor.io/) and press **Open**:

- **A web page with a torrent on it** — say, an item page on archive.org. Webtor finds the torrent on the page and opens it. If the page has several, you pick one by name and size.
- **A direct link to a video or audio file.** It opens like a file from a torrent: Stream plays it in the browser even if your device can't handle the format, and Download saves it.
- **A public post with a video** on [X (Twitter)](https://webtor.io/twitter-video-downloader), [TikTok](https://webtor.io/tiktok-video-downloader), [Streamable](https://webtor.io/streamable-video-downloader), [Pinterest](https://webtor.io/pinterest-video-downloader) or [Imgur](https://webtor.io/imgur-video-downloader), a [Twitch clip](https://webtor.io/twitch-clip-downloader), or a post in a public [Telegram](https://webtor.io/telegram-video-downloader) channel. Watch the video right away or download the file. If a post has several videos, choose one.

Links to posts are for your own videos, or ones whose author lets you save them. Only public posts open — the ones anyone can see without signing in. Private posts, removed videos and videos locked to a region don't, and the quality is what the service shows to anyone who isn't signed in.

Not sure what to paste? Press **Try the demo** under the field. There are five examples to play with: a torrent, a web page with a torrent, a link to a video file, and posts on X and TikTok.

Anything you open by link works the way torrents do. Add it to your library: links land in **Links**, videos from posts in **Clips**. Or save it to Vault, and Webtor keeps its own copy: the file opens from it even if the source changes or deletes the original. (Vault copies need an https link.)

## Collections

Group your library the way you like: "Weekend movies", "For the kids", "Concerts".

- **Select a few items** in the library and press **To collection**. Pick a collection or type the name of a new one.
- **On a torrent's page**, the library button now has a menu: add to the library and to a collection in one go.
- **An item can be in several collections.** Taking it out of a collection keeps it in the library, and deleting a collection never deletes anything from it.
- **Free for every account**, up to 100 collections.

If your plan includes WebDAV or S3, your collections are there too, as folders inside **collections/**. To add something, copy its folder from **all/** into a collection with rclone or Cyberduck. The [WebDAV instructions](https://webtor.io/instructions/webdav) have the details. Collections are also in the API and in webtor-cli 1.14.

## A Library That Sorts Itself

Until now everything sat in one long list. Now the library has two rows of tabs:

- **Source** — All, Torrents, My files, Links.
- **Media** — Movies, Series, Clips and Other.

Every row shows a poster or a frame from the video, and where the item came from: a torrent, your own files, or the site it was linked from. Things you saved to Vault carry a small Vault mark, with a clock on the ones about to expire — so you see at a glance what needs attention.

On a phone, the tabs sit in one line you can scroll sideways.

## Paid on Patreon from Another Email?

Until now a Patreon membership went to the Webtor account with the same email. If you signed in with a different one, your plan simply didn't show up.

Now open your profile and press **Link Patreon**. The membership moves to the account you actually use, and signing in with Patreon opens that same account. Changed your mind? **Unlink** is right there.

## Small Things in the Player

- **If playback hasn't started in 30 seconds,** the player tells you instead of spinning forever. Tap the note and you get three ways out: download the file, try again, or tell us about the problem.
- **If it can't start at all,** the player says so right away, without a long wait.

## Improved Stability

- Jumping to the middle of some videos could end in an error. They play now.
- A broken reply from a torrent tracker could interrupt streams on one of our servers. Not anymore.
- In the Stremio add-on, releases without a language tag now count as English. If you keep only English, they no longer disappear from the list.
- Opened the sign-in email on another device? You now press **Confirm sign-in** there. A link opened by accident — or by a mail app checking it — signs no one in on its own.

Thanks for using Webtor. More coming soon.
