# Research: sources/linux/drivers/mfd/twl4030-audio.c

## Purpose
This platform MFD driver manages the TWL4030 audio submodule and creates codec and/or vibra child devices. It also exports reference-counted resource controls for codec power and APLL.

## Important APIs/Data Structures
`struct twl4030_audio` stores audio MCLK, a mutex, resource descriptors, and up to two MFD cells. `struct twl4030_audio_resource` tracks request count, register, and mask. Exported APIs are `twl4030_audio_enable_resource()`, `twl4030_audio_disable_resource()`, and `twl4030_audio_get_mclk()`. The global `twl4030_audio_dev` is used by exported helpers.

## Control Flow
Probe validates platform data or OF node, allocates state, obtains MCLK from `twl_get_hfclk_rate()`, programs APLL input frequency, initializes resource descriptors for codec power and APLL, detects codec and vibra children from platform data or OF, stores drvdata/global pointer, and calls `mfd_add_devices()` for the selected children. Remove removes children and clears the global pointer.

## Dependencies
The file depends on TWL core exported register/HFCLK helpers, MFD core, OF child detection, platform data from `linux/mfd/twl4030-audio.h`, and platform driver infrastructure.

## Integration Points
Codec and vibra child drivers bind to `twl4030-codec` and `twl4030-vibra`. Those or related drivers call the exported resource helpers to enable/disable shared audio hardware. Device tree uses `ti,twl4030-audio` and optional `codec` child or `ti,enable-vibra`.

## Risks
The exported helpers assume `twl4030_audio_dev` is valid; calls before probe or after remove would dereference NULL. Register read/write return values are ignored in resource set/get paths. Resource disabling returns `-EPERM` if the request count is already zero, so users must balance enable/disable calls.

## Test/Build Signals
Signals include successful MCLK mapping for 19.2/26/38.4 MHz, child creation based on DT/platform data, correct resource reference counting, and observable register updates in the TWL audio module.
