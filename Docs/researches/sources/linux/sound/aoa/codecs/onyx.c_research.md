# Research: sources/linux/sound/aoa/codecs/onyx.c

## Purpose
Implements the AOA Onyx/PCM3052 codec driver, including I2C register access, ALSA controls, transfer capabilities, clock/rate setup, suspend/resume, and `aoa_codec` registration.

## Important APIs/Data Structures
Key structures/functions include `struct onyx`, I2C `onyx_driver`, ALSA controls for volume/input gain/capture source/mute/SPDIF bits, `onyx_register_init()`, `onyx_prepare()`, `onyx_switch_clock()`, `onyx_init_codec()`, and `onyx_exit_codec()`.

## Control Flow
I2C probe allocates codec state and registers an `aoa_codec`. When the fabric accepts it, `onyx_init_codec()` creates ALSA controls/devices, initializes registers, and exposes transfer info. Prepare/open/close/clock callbacks program digital/analog format and SPDIF status according to the soundbus stream.

## Dependencies
Depends on AOA core APIs, ALSA controls/devices, I2C, soundbus codec-info contracts, GPIO reset/mute support from fabric runtime, and Onyx register definitions in `onyx.h`.

## Integration Points
Built by `SND_AOA_ONYX`; discovered as an I2C codec and attached by the layout fabric to a soundbus device with connection bitmasks.

## Risks
Register cache and hardware writes must stay synchronized across suspend/resume. SPDIF control state has multiple ALSA controls touching shared register bits. Fabric-provided GPIO and connection data determine which controls are meaningful.

## Test/Build Signals
Build signal is `snd-aoa-codec-onyx`. Runtime signals include I2C probe/remove, codec attach, ALSA mixer controls, successful register init, stream prepare at supported rates, and resume restoring state.
