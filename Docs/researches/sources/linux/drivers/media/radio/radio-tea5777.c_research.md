# Research: sources/linux/drivers/media/radio/radio-tea5777.c

## Purpose
`radio-tea5777.c` is a reusable V4L2 implementation for Philips TEA5777 AM/FM tuner chips. Board drivers provide raw register read/write operations; this file supplies frequency conversion, AM/FM band handling, mute, mono/stereo, hardware seek, V4L2 ioctls, and video-device registration.

## Important APIs/Data Structures
The exported API is `radio_tea5777_init()`, `radio_tea5777_exit()`, and `radio_tea5777_set_freq()`. It operates on `struct radio_tea5777` from the header. `bands[]` defines FM and AM ranges. Many `TEA5777_W_*` and `TEA5777_R_*` masks encode the 48-bit write register and 24-bit read register.

## Control Flow
Initialization builds a default write register, tunes 90.5 MHz, configures a V4L2 video device, creates the mute control, and registers the radio node. Frequency set chooses FM or AM by frequency, clamps to the selected band, computes PLL values using IF offsets and step sizes, updates mono and band bits, calls the board `write_reg()`, invalidates cached reads, and records the rounded V4L2 frequency. Reads update the cached status register, optionally forcing a write first for hardware quirks. Seek programs bounds, enables search, polls status until station found, band limit, timeout, or signal interruption, then clears search state.

## Dependencies
This file depends on V4L2 core/control/event/file-handle APIs, scheduler timeouts, and board-provided `radio_tea5777_ops`.

## Integration Points
It is used by board drivers such as `radio-shark2.c`. The embedding driver fills card name, bus info, AM support, quirks, private data, operation callbacks, and module owner.

## Risks
Seek state is maintained in the same write register used for normal tuning, so error paths must restore bits and frequency. `write_before_read` devices depend on `needs_write` consistency. AM support is conditional; callers must set `has_am` correctly.

## Test/Build Signals
Build requires the header and V4L2. Runtime signals include successful board transport callbacks, registered radio node, correct AM/FM band enumeration, mute/stereo behavior, bounded seek results or `-ENODATA`, and clean `radio_tea5777_exit()` unregistering controls/video state.
