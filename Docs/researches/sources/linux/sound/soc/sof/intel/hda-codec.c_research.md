# Research: sources/linux/sound/soc/sof/intel/hda-codec.c

## Purpose
This file provides HDaudio codec support for SOF HDA platforms. It detects codecs, registers HDA codec devices, requests codec drivers, manages jack wake behavior, handles CORB/RIRB command I/O, and integrates i915 display audio power.

## Important APIs/Data Structures
Public exports include `hda_codec_probe_bus`, `hda_codec_detect_mask`, `hda_codec_jack_wake_enable`, `hda_codec_jack_check`, command I/O helpers, RIRB status helpers, codec wake control, codec removal, and i915 init/exit/display-power helpers. Important local data includes the `codec_mask` module parameter, `CODEC_PROBE_RETRIES`, and `IDISP_VID_INTEL`.

## Control Flow
Codec detection reads `STATESTS` into `bus->codec_mask` and optionally filters it with the module parameter. Probing sends a root vendor-ID verb to each candidate address, allocates `hdac_hda_priv`, creates an HDA codec device, marks Intel display codecs as needing display power, and requests a matching codec module with generic fallback. Suspend/resume paths stop or restart command DMA only when active. Jack wake paths update WAKEEN based on codecs with jack tables and request resume on wake checks.

## Dependencies
The file depends on HDA codec core APIs, HDA extended bus support, SOF debug nocodec flags, `hdac_hda` codec-private data, module loading, and optional i915 HDMI audio integration.

## Integration Points
HDA controller initialization calls codec detect, command I/O setup, RIRB clearing, and wake control. HDA bus link-power code and i915 helpers coordinate display codec power references. Codec devices are removed through the extended bus device-remove path.

## Risks
Codec probing must handle no-driver and fallback cases cleanly; `device_attach()` returning zero is converted to `-ENOENT`. Nocodec debug mode bypasses most operations. Display codec probing requires an audio component, and power references must be balanced across probe, link power, and exit paths. RIRB clearing order is important to avoid masking response interrupts.

## Test/Build Signals
Build coverage requires codec-related HDA SOF configs, with optional HDMI/i915 coverage. Runtime signals include `codec_mask` detection logs, successful codec module binding, jack wake events after suspend, clean command I/O suspend/resume, and correct display power enable/disable for iDisp codecs.
