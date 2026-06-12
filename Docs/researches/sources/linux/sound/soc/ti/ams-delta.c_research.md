# Research: sources/linux/sound/soc/ti/ams-delta.c

## Purpose
This file implements the ASoC machine driver for the Amstrad E3/Delta videophone. It connects an OMAP McBSP CPU DAI to the CX20442 voice codec, controls handset and handsfree paths through DAPM/GPIOs, and optionally exposes modem-controlled codec configuration through a TTY line discipline.

## Important APIs/data structures
Important state includes handset/handsfree mute GPIOs, modem-codec mux GPIO, hook-switch jack, CX20442 codec pointer, modem command timer, and spinlock-protected mute/config-pulse flags. DAPM widgets/routes model mouthpiece, earpiece, microphone, and speaker. `ams_delta_audio_controls` exposes an `Audio Mode` enum. The DAI link connects `omap-mcbsp.1` to `cx20442-codec`.

## Control flow
Probe gets mute GPIOs and registers the card. Card init stores the codec component, creates hook-switch resources, obtains the modem-codec GPIO, installs a fallback mute DAI op if needed, registers TTY line discipline `cx81801`, and disables selected pins initially. The line discipline opens only after the codec is available, passes received data to V.253 helpers, links hook-switch pins after the first modem response, and pulses the modem-codec mux after complete command responses. Playback startup/shutdown or codec mute callbacks toggle digital mute. Remove unregisters the line discipline and card.

## Dependencies
The driver depends on OMAP McBSP platform naming, CX20442 codec support, TTY line discipline APIs, V.253 modem helper ops from the codec header, GPIO descriptors, timers, spinlocks, ASoC DAPM, and jack GPIO helpers.

## Integration points
Kconfig selects this driver for `SND_SOC_OMAP_AMS_DELTA` and selects `SND_SOC_CX20442`. Userspace must attach line discipline 19 to the modem TTY to enable full modem-mediated controls.

## Risks
The code has global state and assumes a single AMS Delta card. Runtime behavior depends on userspace line-discipline activation. Mute and modem command pulses share the same mux GPIO, requiring careful timer/spinlock sequencing. If the codec DAI already has ops, the file uses startup/shutdown fallback instead of replacing mute ops.

## Test/build signals
Build requires TTY, CX20442, and OMAP McBSP support. Runtime signals include card registration errors, GPIO acquisition errors, line discipline registration warnings, and hook-switch GPIO warnings. Tests should cover audio mode control before/after line discipline activation, hook-switch DAPM changes, mute transitions, and driver removal.
