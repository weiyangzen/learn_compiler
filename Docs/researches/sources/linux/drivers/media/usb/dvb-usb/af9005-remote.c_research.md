# Research: sources/linux/drivers/media/usb/dvb-usb/af9005-remote.c

## Purpose
This file provides the optional legacy remote-control decoder and key map for AF9005-based DVB-T USB devices. It decodes raw timing samples returned by the AF9005 firmware into Linux input key codes.

## Important APIs/data structures
- `rc_map_af9005_table[]` maps two AF9005 remote code families to Linux `KEY_*` values.
- `rc_map_af9005_table_size` exports the table length for the main AF9005 driver.
- `repeatable_keys[]` limits repeat events to volume and channel keys.
- `af9005_rc_decode()` parses mark/space timing data, identifies repeats, reconstructs a 32-bit command, validates the `0xfe` prefix and data/inverted-data pair, and sets `REMOTE_KEY_PRESSED` or `REMOTE_KEY_REPEAT`.
- `EXPORT_SYMBOL()` exposes the decode function and key table to `af9005.c` through `symbol_request()`.

## Control flow
`af9005.c` dynamically requests `af9005_rc_decode`, `rc_map_af9005_table`, and `rc_map_af9005_table_size` during module init. When the core driver polls the remote, it passes the firmware-provided pulse buffer to `af9005_rc_decode()`. If the first timing pair looks like a repeat gap, only the repeatable key list can generate a repeat event. Otherwise, buffers with at least 33 timing quads are shifted into a 32-bit value, validated, matched against `rc_map_af9005_table`, and returned as a legacy DVB USB remote event.

## Dependencies
The file depends on `af9005.h` for DVB USB types, debug/status macros, `rc_map_table`, `rc5_custom()`, and `rc5_data()` accessors. It also depends on Linux input key codes and the legacy DVB USB remote-state constants used by `af9005.c`.

## Integration points
The primary integration is the symbol-based optional coupling with `af9005.c`; if this module or built-in object is unavailable, the main driver disables remote polling. The decoder consumes raw data collected by `af9005_rc_query()` and returns events through the DVB USB legacy remote infrastructure.

## Risks
- Timing thresholds are simple mark/space comparisons and may be brittle across remotes or noisy USB samples.
- Only volume/channel keys repeat; users may expect navigation or numeric repeat behavior but it is intentionally suppressed.
- The table uses RC5 helper accessors while the raw validation resembles a NEC-style inverted-data frame, so future conversions to modern rc-core need careful semantic review.
- The decoder silently ignores malformed or unknown frames, which is good for noise but makes diagnostics sparse unless debug is enabled.

## Test/build signals
Build signals include exported symbols resolving for the AF9005 main module and no duplicate symbol conflicts when built in. Runtime signals are successful remote map registration in `af9005_usb_module_init()`, key press logs with debug enabled, expected Linux input events for mapped keys, and repeat events only for the four repeatable keys.
