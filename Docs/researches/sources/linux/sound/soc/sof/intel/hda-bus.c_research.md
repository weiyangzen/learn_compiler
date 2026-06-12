# Research: sources/linux/sound/soc/sof/intel/hda-bus.c

## Purpose
This file initializes and tears down the HDA bus abstraction used by Intel SOF HDA platforms. It supports both full HDA link builds and reduced builds without HDA link support, with optional codec-specific bus operations.

## Important APIs/Data Structures
The public APIs are `sof_hda_bus_init()` and `sof_hda_bus_exit()`. When HDA audio codec support is enabled, `bus_core_ops` supplies command, response, and link-power callbacks. Internal helpers include `update_codec_wake_enable()` and `sof_hda_bus_link_power()`.

## Control Flow
Bus initialization either calls `snd_hdac_ext_bus_init()` with codec-aware operations, calls it without codec operations, or manually initializes the minimal `hdac_bus` fields when HDA link support is disabled. For codec builds, link-power changes update WAKEEN for disabled links and release controller display-power references when the iDisp codec link powers down. Bus exit calls `snd_hdac_ext_bus_exit()` only for HDA link builds.

## Dependencies
The file depends on HDA core types, HDA codec and i915 display power integration when enabled, SOF private conversion helpers such as `sof_to_bus()`, and platform chip information to enable PIO commands for ACE 2.0 and newer hardware.

## Integration Points
HDA probe code calls `sof_hda_bus_init()` before stream, codec, and controller setup. Codec probing and power-management code rely on the bus fields and link-power operation installed here.

## Risks
Conditional compilation changes bus behavior significantly. A build without HDA link support must still initialize enough fields for shared code to work. WAKEEN updates are tied to link-power state and codec address; incorrect handling can break jack wake or display audio power sequencing.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_SND_SOC_SOF_HDA_LINK` and `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC`. Runtime signals include initialized stream lists, valid bus index and IRQ defaults, link-power callbacks being invoked, and no leaked HDA bus resources on exit.
