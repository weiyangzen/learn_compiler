# Research: sources/linux/sound/hda/codecs/hdmi/simplehdmi.c

## Purpose
Provides a lightweight HDMI codec implementation for non-generic or legacy codecs with one fixed converter and one fixed pin, and exports simple helper functions used by legacy NVIDIA MCP support.

## Important APIs/Data Structures
- Exported helpers include `snd_hda_hdmi_simple_probe()`, remove, build PCMs, build controls, init, unsolicited-event handling, and PCM open.
- `simple_pcm_playback` defines a basic two-channel playback stream using HDA multi-out digital open/close/prepare helpers.
- `simplehdmi_codec_ops` registers the simple implementation for VIA HDMI codec IDs.
- `struct hdmi_spec` is still used, but only one pin and one converter are allocated.

## Control Flow
- Simple probe allocates `hdmi_spec`, initializes one-element pin and converter arrays, sets the multi-out digital NID, stores the fixed pin/converter NIDs, and installs the simple playback template.
- Build PCMs creates a single `HDMI 0` PCM and copies the stream template, adjusting channel maximum from widget capabilities when appropriate.
- Build controls creates digital output controls and an ALSA jack.
- Init enables pin output, unmutes the pin output amplifier when present, and enables jack detection.
- PCM open applies channel constraints and opens the digital multi-out path; close and prepare delegate to HDA multi-out helpers.

## Dependencies
- Depends on `hdmi_local.h`, HDA jack helpers, generic HDA multi-out/SPDIF helpers, and ALSA jack creation.
- Legacy users such as `nvhdmi-mcp.c` import the exported simple HDMI helpers from namespace `SND_HDA_CODEC_HDMI`.

## Integration Points
- Registers `simplehdmi_driver` for VIA VX900 HDMI/DP codec IDs.
- Provides helper exports for other simple fixed-NID HDMI drivers that need custom PCM callbacks but not generic parser complexity.

## Risks
- Fixed one-pin/one-converter allocation cannot represent MST, multiple outputs, or dynamic converter routing.
- Remove frees arrays and `spec` directly instead of using the generic spec-free helper; callers must only use this path for simple-probe allocations.
- Jack handling marks all jacks dirty on unsolicited events, which is coarse but acceptable for the simple model.

## Test/Build Signals
- Build signal: simple helpers export in `SND_HDA_CODEC_HDMI`, and VIA IDs register through `module_hda_codec_driver`.
- Runtime signals: one HDMI PCM and jack appear, pin output is enabled at init, and digital multi-out prepare/close paths handle playback.
