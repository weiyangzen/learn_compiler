# Research: sources/linux/drivers/input/misc/pcspkr.c

## Purpose
This file implements the classic PC speaker beeper as a platform input device. It handles `EV_SND` events and programs PIT counter 2 and port `0x61` to generate or stop tones.

## Important APIs/Data Structures
The main API is `pcspkr_event()`, assigned as the input device event callback. It accepts `SND_BELL` and `SND_TONE`, maps nonzero bell to 1000 Hz, computes a PIT divisor from `PIT_TICK_RATE`, and uses `i8253_lock` while programming I/O ports `0x43`, `0x42`, and `0x61`.

## Control Flow
`pcspkr_probe()` allocates an input device, sets ISA identity fields, enables `EV_SND` with `SND_BELL` and `SND_TONE`, assigns the event callback, registers input, and stores it as platform driver data. Remove unregisters the input device and turns the speaker off. Suspend and shutdown also call `pcspkr_event()` with zero bell to mute hardware.

## Dependencies
The driver depends on platform bus registration, the input core, PIT/i8253 definitions, raw spin locking, and direct x86-style I/O port access. It registers as platform driver `pcspkr` and exposes alias `platform:pcspkr`.

## Integration Points
The platform device is usually created by architecture/platform code for systems with PC speaker hardware. User space emits sound events to the `PC Speaker` input device.

## Risks
The driver directly manipulates legacy I/O ports and assumes PIT-compatible hardware. Unsupported event types return `-EINVAL`. Tone values outside `21..32766` disable the counter. Suspend/shutdown muting assumes port access remains valid at that stage.

## Test/Build Signals
Build hooks are `module_platform_driver(pcspkr_platform_driver)` and `MODULE_ALIAS("platform:pcspkr")`. Testing should cover bell and tone events, invalid event rejection, mute on zero/out-of-range values, remove/suspend/shutdown muting, and concurrent sound events under the PIT lock.
