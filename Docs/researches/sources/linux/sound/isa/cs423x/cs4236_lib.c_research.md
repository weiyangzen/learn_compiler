# Research: sources/linux/sound/isa/cs423x/cs4236_lib.c

## Purpose
This file implements enhanced CS4235/CS4236B/CS4237B/CS4238B/CS4239 support on top of the ALSA WSS core. It validates control-port access, initializes extended/control registers, installs enhanced rate/format callbacks, implements PM state save/restore, and exposes chip-specific mixer controls including 3D and IEC958 controls.

## Important APIs and Data Structures
The exported entry points are `snd_cs4236_create()`, `snd_cs4236_pcm()`, and `snd_cs4236_mixer()`. Important static data includes `snd_cs4236_ext_map[]`, the ratnum clock table and `hw_constraints_clocks`, TLV dB scales, `snd_cs4236_controls[]`, `snd_cs4235_controls[]`, IEC958 controls, and per-chip 3D control arrays. The implementation uses `struct snd_wss` images: `image[]`, `eimage[]`, and `cimage[]`.

## Control Flow
`snd_cs4236_create()` first calls `snd_wss_create()`. If the hardware is not CS4236B-family, it returns the WSS chip unchanged. For enhanced chips it validates `cport` by comparing control register C1 with the CS4236 extended version register, initializes control registers C0-C8, installs rate and format callbacks, installs PM callbacks, initializes extended registers and compatible WSS registers, and returns the configured chip. PCM creation calls `snd_wss_pcm()` and clears joint-duplex info. Mixer creation adds either CS4235/CS4239 controls or CS4236-family controls, then adds hardware-specific 3D controls and IEC958 controls where supported.

## Dependencies
The file depends on ALSA WSS register helpers, raw control-port I/O, ALSA PCM hardware constraints, ALSA control/TLV APIs, IEC958 constants from `sound/asoundef.h`, and WSS hardware identifiers. It is linked into the CS4236 module by the cs423x Makefile.

## Integration Points
The card-level CS4236 driver calls these helpers after resource discovery. The library mutates the `struct snd_wss` callback fields (`rate_constraint`, `set_playback_format`, `set_capture_format`, `suspend`, `resume`) so the generic WSS PCM engine uses CS4236-specific rate and register programming. Mixer controls operate directly on WSS, extended, and control register images.

## Risks
Enhanced chips fail creation when `cport` is absent or the C1/version comparison fails. Mixer metadata is densely encoded into `private_value`; errors in masks or shifts can affect user-visible controls. IEC958 toggling enters WSS MCE mode and pulses control bits with delays, so lock ordering around `mce_mutex` and `reg_lock` is important. PM skips selected registers during restore, reflecting hardware quirks that should not be simplified without testing.

## Test and Build Signals
Build signals include successful linkage with `cs4236.c` and WSS helpers. Runtime validation should cover enhanced and non-enhanced chip creation, rate constraints for the ratnum clocks, playback/capture format programming, mixer get/put for WSS/extended/control-backed controls, IEC958 enable/status controls on CS4237B/CS4238B, and suspend/resume image save/restore.
