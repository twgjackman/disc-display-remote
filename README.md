# Disc Display Remote — production v1.8

A mobile-first, offline-capable progressive web app controlling the physical Gregg Jackman framed disc collection over Web Bluetooth. Production source deliberately contains no BLE debug/log/serial/board-test controls.

- **Production:** https://twgjackman.github.io/disc-display-remote/
- **Preserved diagnostics:** branch `dev/diagnostics-2026-11-18`
- **Browser support:** Android Chrome and compatible desktop Chrome/Edge, HTTPS required.
- **Bluetooth:** OS/browser picker on first authorization; previously permitted device reconnection with `getDevices()` where supported.
- **Firmware:** firmware enforces BLE authorization, not the web page. Current Bluedroid firmware GATT command characteristic lacks authenticated bond/write requirement; secure this before treating the device as paired-only.
- **Known limitations:** direct track selection and arbitrary seeking have no BLE command in inspected firmware. Controls are visible as non-destructive previews, with explicit explanation. No remote low-power switch because it would terminate BLE.
- **Art:** `assets/frame.webp` is an optimised image derived from the user-provided frame mock-up. Future square album artwork and high-resolution disc crops can be added in `assets/covers` and `assets/discs` without changing the interaction design.
- **Hardware layout:** 57 discs arranged 11,12,12,11,11; four non-disc artwork folders 58–61 selected via the e-ink artwork target.
- **Album catalog:** fetched from the ESP32's three-item GATT catalogue pages; cached in browser localStorage for faster offline browsing. Album details and names are furnished by the ESP32 when connected.

This webapp does not stream sound from the phone; it controls the frame's microSD audio player and its paired speaker.

## Future firmware additions
1. BLE bonding + authenticated encrypted write; physical enrolment distinct from triple-flick Audio speaker discovery.
2. Command for selecting an explicit track, and capability indicator.
3. Seek relative/absolute command with safe SD-audio task queue.
4. Carousel interval and LED brightness reporting; user-facing low-power command only with a recovery mechanism.

## v1.1 artwork and track listings
- 57 physical disc pictures extracted from `Discs 2x4.pptx` and packed into an 8×8 responsive WebP sprite atlas.
- 61 square album covers and 887 track-list entries extracted from `Track Listing.docx` and packed into a 400px-per-cell 8×8 WebP cover atlas.
- Word image relationship order for the first eleven albums differs from album order; corrected by matching artwork to PowerPoint source.
- The last four slots (58–61) are non-disc albums and only use square artwork.
- Original track names are shown in the player and accessible through the library. Track-number jumps and seeking require new BLE firmware commands; clicking a track cannot currently select it.
- Android physical volume keys cannot be redirected to independent Bluetooth GATT volume through an ordinary PWA; v1.1 adds clear on-screen +/- steps alongside the slider/vertical swipe.

## v1.2 layout and interaction
- The frame is rebuilt from individual `Discs 2x4.pptx` images, with certification colours read from picture outlines: silver = black, gold = gold, platinum = white.
- Textured platinum backplates are taken from the PowerPoint oval fill: slot 3 ×3 blanks, 10 ×4, 13 ×1, 20 ×1, 23 ×2, 26 ×1, 28 ×1, 44 ×1, 45 ×4, 48 ×1. Front artwork is counted as one additional platinum.
- Landscape displays five physical rows and a Grammy/live album target at visual position 58. Tap targets travel with their circle images rather than relying on coordinates over a flattened screenshot.
- Portrait transposes physical rows into five vertical columns; each column has matching first/last disc heights. Spacing is weighted for platinum stacks to avoid overlap.
- Search returns albums by artist/title, then matching tracks grouped by artist and album. Search dialog is top-aligned and keyboard-aware.
- Now Playing is a portrait overlay that can be dismissed via the grabber, with art zoom, vertical volume slider, and decorative stereo activity meters. Meters are illustrative, not audio level measurements.
- Physical phone hardware volume keys cannot be captured by the browser PWA. BLE playback and settings retain the production command set. Direct track jump and scrubbing still require firmware support.
- Production source retains no diagnostic or simulated-system BLE controls.

## v1.3 interface refinements
- Landscape player: full viewport two-column layout, no permanent topbar, no Now Playing heading, no collection eyebrow; just a compact X to return to the frame. The left column fits album/volume/playback controls on one landscape screen while the right track list scrolls independently.
- Landscape frame: the wood-textured bottom strip now contains the Now Playing chip, a text-width sales plaque, and a background-free settings icon.
- Landscape Settings modal is centred, bordered on all four sides and constrained to the available screen height. The BLE override explanatory line has been removed (behaviour unchanged).
- Portrait: "View all" removed; search icon only; persistent footer button renamed to "Now Playing."
- Portrait album stacks: reflective jewel-side CD undersides show successive exposed TOP edges; the printed album is the bottom/front disc of the stack. The first and last printed album images of all five columns align, including the Ultimate Kylie stack.
- Portrait player drawer: wider grabber, inset from the top; pointer dragging moves the whole drawer. Short drag springs back; passing a dismissal threshold sends it offscreen to reveal the collection. Simply tapping no longer closes it.
- Visible physical disc numbers removed from interface labels, tooltips and metadata; numeric slot IDs remain private BLE protocol details.
- Stereo meter animation uses an absolute-height green -> yellow -> orange -> red gradient. Lower green readings do not show higher-level colours. Meter movement is illustrative, not derived from audio sample levels.
- Original generated blank CD underside art was created for this project, and cached offline. The previous brushed metal disc image remains in the repository history.

## v1.4 detail fixes
- Removed the visible percentage beneath the vertical Now Playing volume slider. The native range input remains fully labelled for assistive technology.
- Track numbers displayed in Now Playing and track search are calculated from the source listing. A combined recording explicitly containing the next track number is labelled as a range (e.g. 03–04), and the following entry advances to 05. Audio file indices and catalogue titles are left unchanged.
- Reversed multi-platinum layers: printed album artwork is now the top/front disc in both orientations, and reflective jewel-side CDs project below in portrait or to the right in landscape. Portrait column bottoms align to the entire final stack, not just the printed artwork.
- Reflective CD iridescence changes with vertical scrolling. An optional **Enable tilt** action in Settings activates motion input where the browser permits it, requesting sensor permission only on user interaction when required; scrolling always works. Motion preference is respected.
- Grammy/e-ink square proxy now shows the active ring when any non-disc album (58–61) is selected.
- The Live Albums modal is centred in landscape with visible borders and safe-height scrolling.
- No new ESP32 or BLE commands; no diagnostics in production.

## v1.5 notes
- Platinum stacks reverted to printed-album-at-bottom/front orientation. In portrait, silver jewel-side discs protrude above the printed album and all five columns align at the bottom of the last printed album. Landscape stacks protrude to the left.
- Prism overlay contains exactly two diametrically opposite coloured arcs plus two small specular highlights. Animation is **input-driven**, not continuous: scroll, wheel and touch movement move the prism; phone orientation plus DeviceMotionEvent accelerationIncludingGravity contribute after tapping Enable tilt.
- Settings shows live tilt angles and accelerometer X/Y/Z readings when browser permissions and sensors provide them. Motion APIs are best-effort, not guaranteed on all PWA browsers.
- Portrait default header now says Browse Music, and the selected album no longer has the From the framed collection subtitle.
- Now Playing has separate collapsible Info and Tracks panels. Both panels can be closed/opened from their headers. Info uses the exact album sequence from the uploaded Dad Record Sales.xlsx, Sheet1, with the 56 positive Min sales cells in column T mapped to album catalogue IDs 1–56. Values are rounded to nearest 1,000 for display; original values are stored in the separate JSON.
- Sales and certification data unavailable in the workbook for Queen's Concerts (57) and the four special/live albums (58–61), so these display a missing-data note. Sheet certification counts are presented as UK for the unqualified Album/Singles H–J and C–E columns; other columns have explicitly named countries.
- Press and hold either Carousel control for ~550 ms to open a mode-aware explanation without changing its state. Short tap still toggles.
- Portrait player sheet starts below the phone top edge, uses translucent glass styling, and keeps a full-width drag handle. Close X icons use centered SVG paths. Settings modal is centered with all four borders and viewport-safe height.
- Production BLE command set remains unchanged; no diagnostic commands are exposed.

## v1.6 changes
- Now Playing Info is an inline, non-collapsible section beneath the transport controls in both orientations. The source/rounding footnote is removed.
- Certified sales labels display the exact `minSales` data from the user's spreadsheet, formatted to three significant figures (e.g. 1,360,648 → 1,360,000), without rewriting the source data. Certification badges and awards remain.
- Tracks box always remains open. Albums with multiple explicitly grouped disc sections in the bundled catalog (currently Pino Daniele's *Quando*, six sections) have individually collapsible, keyboard-accessible sections. Albums with one set of tracks show a flat list. Collapsed state is remembered per session during status updates.
- In portrait the track panel stretches edge-to-edge within the Now Playing drawer while artwork, controls, and Info retain a comfortable maximum reading width.
- Portrait Now Playing uses the drag handle without an X. Landscape retains its X to return to the frame.
- Tilt-driven iridescence starts automatically where Chrome Android supplies orientation/accelerometer events; scrolling remains supported. The Settings motion toggle and readings were removed. On platforms requiring explicit permission, motion may remain unavailable until supported by the browser, but the scroll effect does not depend on it.
- Matching album disc artwork is shown beside grouped track search results, rather than repeating the disc for each track.
- Disc artwork in the physical-frame/portrait collections is drawn fractionally inset within certification-colour backings. This prevents selection rings from covering the art and avoids transparent gaps; selection outlines attach to the backing rather than the picture.
- No change to firmware/BLE command set or diagnostic-free production policy.

## v1.7 corrections
- The frame footer uses explicitly assigned grid columns. When Now Playing is hidden in E-ink/LED modes, the plaque stays in the exact centre and the gear remains in the far-right corner.
- Landscape Now Playing returns to a simple left column for artwork, playback and volume, and right column for **inline Info above Tracks**. The right-hand Tracks panel scrolls independently.
- Combined-number track entries preserve the display range (e.g. 03–04) but remove corresponding redundant embedded numbers from display titles (e.g. Tracy Chapman – Born to Fight & Tracy Chapman – Freedom Now). Raw track listings and WAV indices are untouched. Titles such as 4 AM remain intact.
- The connection icon now uses a centred SVG instead of an offset typographic record glyph.
- The connected landscape app is constrained to the visual viewport. Its columns scroll internally on small-height screens instead of overflowing the page.
- Removed the user-visible production/diagnostics footer from Settings.
- The portrait Now Playing grabber uses approximately 92% of the available header width.
- The circular picture-disc sprites from the supplied PowerPoint **already contain** black, white and gold certification borders, including printed rim text. v1.6 added a duplicate CSS backing rim; v1.7 removes it and uses the original complete artwork with circular selection highlights aligned to the original image bounds. No firmware/BLE protocol commands were changed.

## v1.8 refinements
- The full circular album image atlas was rebuilt from the ORIGINAL `Discs 2x4.pptx` embedded pictures, with each image crop matched against the old atlas and the PowerPoint's own black/white/gold outline colour. The 57 circular artwork crops now have the thin certification rim **outside** the complete image instead of overlapping album artwork. The old asset remains in Git history; the app and offline cache load `assets/discs-v18.webp`.
- The portrait default page hides the redundant current mode/album strip. Artist and year remain under the selected circular artwork.
- Info badges now use adjective names for countries: German, French, Dutch, Italian, Irish, Canadian; US and UK remain as given.
- Tap the selected circular album artwork in portrait to open the full-screen square album cover. The full-screen view includes album title, artist, year, the same certifications, three-significant-figure certified sales and awards shown in Now Playing.
- Both the player artwork and the selected portrait art use the same full-screen dialog. No BLE firmware or command changes.


## Certification reconciliation (v1.9.2)

All 57 physical award-disc slots were reconciled against the PowerPoint ring artwork and the original sales data: 56 records from `Dad Record Sales.xlsx`, plus the manually curated Party at the Palace entry. Black = Silver, gold = Gold, white = Platinum; the highest certification determines the ring. Kathy's Grammy-art disc is not an award-ring certification.

- The workbook lists the six Status Quo titles in a different sequence from the physical frame; sales/certifications are now mapped to their correct titles rather than row order.
- The textual Swedish Platinum award for Gary Moore's *After Hours* and Dutch Gold award for Level 42's *Lessons in Love* are now included. The workbook's recorded sales figures are retained.
- Source-data items to review separately: *The Anniversary Waltz*, *Golden Touch*, and *My Doorbell* are singles, but the workbook uses album thresholds. An external listing reports a Gold single award for *The Anniversary Waltz*, potentially conflicting with its physical black ring. The Dutch Gold certification for *Lessons in Love* is absent from the numeric worksheet columns. No physical ring or source sales figure was changed on these grounds; independently confirm award dates, geographical scope and unit basis before revising them.

The reconciliation verifies consistency with the supplied project records, not a new comprehensive audit of all historical/current certification databases.


## Gregg Jackman’s recording credits (v1.9.3)

The bundled catalogue now includes a `greggCredit` entry for each of the 61 items, with role, release/track-specific scope, status and source URLs. Credits appear in portrait information, the full artwork/details view, and connected player information. Source links are available in the artwork/details view. `verified` indicates credit evidence for the featured release, a named recording on it, or one of its identified original-release companion tracks; `related` explicitly indicates a particular expanded, remix or related single/video release instead of a confirmed credit for the exact studio album; `unconfirmed` is a research gap, not a claim that Gregg did not work on the release.

The source credits include Discogs (artist 53347), recording label metadata, original liner-note transcriptions, the Recording Academy, artist discographies and Gregg’s Sound on Sound interview. Four entries still need direct confirmation: Asia (1982), Eyes of the Universe (1979), the 1990 Free South Africa tribute and the 1986 Prince’s Trust Gala. A small number of related-edition credits are clearly distinguished from the exact recordings included in the display.

Per user confirmation, 4-8 Golden Touch is UK Platinum single (600,000 certified units), 5-3 Anniversary Waltz is UK Silver single (200,000; BPI screenshot confirms the displayed award, distinct from Part One), and 5-9 My Doorbell is UK Silver single (200,000). Ring colours remain unchanged. The source spreadsheet’s other recorded values are retained.


## v1.9.4 — additional tribute research

Expanded the credited work associated with the Asia and Barclay James Harvest discs, while retaining their existing physical artwork, sales and track lists. Asia's *Aqua* (1992) credits Gregg as an additional engineer. *Eyes of the Universe* (1979) credits Martin Lawrence; Gregg's later BJH work is documented on *Ring of Changes* (1983), *Victims of Circumstance* (1984) and *Face to Face* (1987). Family-supplied magazine clippings document his 1988 Mandela multitrack recording and 2006 Prince's Trust broadcast submixes. The 1987 Prince's Trust record further credits him for live and post-production engineering. The 1990 Mandela and 1986 Prince's Trust titles remain unchanged, and their credit sections explicitly distinguish those related events from unverified involvement in the selected performances. The four former unconfirmed entries now include verified related work, classified as `related`, not verified exact-release credits.


## v1.9.5 — Gregg’s career stories

Family-confirmed contributions for Asia (1982) and Barclay James Harvest’s Eyes of the Universe (1979) are uncredited tape operator; for the 1990 Mandela tribute, live broadcast audio with the returning Advision Mobile team; and for the 1986 Prince’s Trust Gala, live recording and post-production at Advision for the album released in 1987. Credit headings are links to career stories and sources beneath collapsible track listings in the artwork details and connected player. Every catalogue entry carries a concise credit line, recording details, additional researched trivia, and references. Family recollections and contemporary clippings are identified with the other sources, without treating absence from printed liner notes as a contradiction. The Grammy/live-recordings menu has no e-ink label for Dan, Toby or Ben. Artwork, ring colours, certifications, sales and tracks are unchanged.


## v1.9.6 — track-list defaults and tribute wording

Track listings open by default when a new album is selected in the artwork details or connected player. Users can still collapse them. Removed the visible family-attribution phrases and non-URL source labels while retaining the credit information, career stories and linked sources.
