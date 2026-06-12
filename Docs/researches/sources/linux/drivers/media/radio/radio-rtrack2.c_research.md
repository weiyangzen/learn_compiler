# Research: sources/linux/drivers/media/radio/radio-rtrack2.c

## Purpose
`radio-rtrack2.c` is a small ISA driver for the AIMSlab RadioTrack II card. It delegates generic V4L2 radio-device handling to the shared `radio-isa` framework and provides only card-specific I/O operations.

## Important APIs/Data Structures
The file registers a `struct radio_isa_driver` with `radio_isa_match`, `radio_isa_probe`, and `radio_isa_remove`. Its `radio_isa_ops` implement allocation, frequency programming, signal detection, and mute/volume. Module parameters provide up to two I/O ports and radio numbers.

## Control Flow
Module init calls `isa_register_driver()` for up to `RTRACK2_MAX` devices. The framework probes configured or known ports, allocates `struct radio_isa_card`, and calls this file's operations. Frequency setting converts the V4L2 low-unit frequency into the card's 15-bit programming word, emits setup bytes, sends ten zero bits, clocks all frequency bits, and finally restores mute state.

## Dependencies
The driver depends on ISA I/O (`outb_p`, `inb`), module parameters, V4L2 headers through `radio-isa.h`, and the shared radio ISA framework.

## Integration Points
All V4L2 ioctls, controls, device registration, region management, and common radio semantics are provided by `radio-isa`. This file supplies the hardware-specific callbacks and supported I/O port list `{0x20f, 0x30f}`.

## Risks
Signal is binary and inverted: bit set means no signal. Frequency programming is timing-sensitive and uses fixed port strobes. The card exposes stereo capability through the framework, but no custom stereo operation is implemented here.

## Test/Build Signals
Build requires the ISA radio framework. Runtime validation is port claim success, `/dev/radioX` registration, tuning across the FM range, mute control changing the output bit, and v4l2-compliance behavior matching the comments that the hardware was tested.
