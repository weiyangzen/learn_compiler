# Research: sources/linux/drivers/media/radio/radio-shark2.c

## Purpose
`radio-shark2.c` drives the Griffin radioSHARK2 USB receiver. It supplies USB register transport and LED support around the shared `radio-tea5777` AM/FM tuner implementation.

## Important APIs/Data Structures
`struct shark_device` contains USB/V4L2 state, embedded `struct radio_tea5777`, optional blue/red LEDs, work item, and a 7-byte transfer buffer. `shark_tea_ops` maps TEA5777 48-bit writes and 24-bit reads onto USB interrupt reports. A `debug` module parameter enables V4L2 debug hexdumps.

## Control Flow
Probe checks interrupt endpoints, allocates state, names/registers the V4L2 device, registers LEDs, fills TEA5777 fields including `has_am` and `write_before_read`, and calls `radio_tea5777_init()`. Writes send command `0x81` plus six register bytes to endpoint `0x05`; reads send command `0x82` and fetch three bytes from endpoint `0x83`. Resume retunes through `radio_tea5777_set_freq()` and reapplies LED state.

## Dependencies
The file depends on USB interrupt transfers, V4L2 device support, `radio-tea5777.h`, workqueues, optional LED class APIs, and PM callbacks.

## Integration Points
The generic TEA5777 layer owns V4L2 ioctls, controls, seek, and frequency logic. This driver owns USB lifetime, LED class registration, hardware register transport, and product matching by `bcdDevice` to distinguish radioSHARK2 from the original model.

## Risks
The device requires the `write_before_read` quirk, so stale or failed writes can affect status reads. LED operations and tuner operations reuse one transfer buffer. Product matching depends on exact USB version fields. Suspend does nothing beyond resume retune.

## Test/Build Signals
Build requires USB and the TEA5777 helper. Runtime signs are endpoint validation, successful `radio_tea5777_init()`, V4L2 AM/FM tuning and seek, LED class devices when enabled, useful debug output at `debug=1`, and clean disconnect through `radio_tea5777_exit()`.
