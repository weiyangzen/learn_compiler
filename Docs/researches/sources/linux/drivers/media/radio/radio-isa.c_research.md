# Research: sources/linux/drivers/media/radio/radio-isa.c

## Purpose
This file implements the shared V4L2 and bus scaffolding for ISA radio drivers. Board drivers supply hardware-specific callbacks; this framework handles device allocation, I/O region claiming, controls, frequency/tuner ioctls, video device registration, and ISA/PNP probe/remove.

## Important APIs/data structures
The exported APIs are `radio_isa_match`, `radio_isa_probe`, `radio_isa_remove`, and under PNP, `radio_isa_pnp_probe` and `radio_isa_pnp_remove`. Internal V4L2 callbacks implement `VIDIOC_QUERYCAP`, tuner get/set, frequency get/set, mute control, and log-status. Frequency bounds are `87*16000` through `108*16000`.

## Control flow
ISA match succeeds when probing is enabled or a module parameter supplies an I/O address. Probe allocates a board card through `ops->alloc`, optionally scans allowed ports through `ops->probe`, validates the selected port, claims the I/O region, registers V4L2 device and controls, initializes the video device, calls optional board init, sets up controls, tunes the default frequency, optionally sets stereo, and registers a radio node. Remove mutes the card, unregisters the node, frees controls/V4L2 device, releases the region, and frees memory.

## Dependencies
The framework depends on ISA/PNP, I/O port access, V4L2 device/ioctl/fh/control/event helpers, and board-specific ops from `radio-isa.h`.

## Integration points
Legacy ISA board drivers such as AimsLab, Aztech, and GemTek instantiate `radio_isa_driver` and reuse this file for common V4L2 behavior. Userspace sees a standard V4L2 radio tuner interface.

## Risks
Automatic probing touches legacy I/O ports and can be unsafe if enabled on incompatible systems. The mute control handler ignores volume control changes unless clustered through mute, so board drivers must account for how `s_mute_volume` is called. The code frees `isa` on several probe error paths, so board allocators must return heap memory compatible with `kfree()`.

## Test/build signals
Build requires `CONFIG_RADIO_ISA`. Runtime signals include successful region reservation, V4L2 device registration, default tuning, control setup, and remove-time muting without leaks or stale I/O ownership.
