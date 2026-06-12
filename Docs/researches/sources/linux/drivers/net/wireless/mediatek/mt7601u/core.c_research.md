# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/core.c

## Purpose
This file provides basic MT7601U hardware polling helpers used during probe, reset, and register wait loops.

## Important APIs/Data Structures
It defines `mt7601u_wait_asic_ready`, `mt76_poll`, and `mt76_poll_msec`. These operate on `struct mt7601u_dev`, read registers through `mt7601u_rr`, and respect `MT7601U_STATE_REMOVED`.

## Control Flow
`mt7601u_wait_asic_ready` polls `MT_MAC_CSR0` for a nonzero/non-all-ones value. `mt76_poll` loops with 10 microsecond delays until masked register bits equal the expected value; `mt76_poll_msec` does the same with 10 millisecond sleeps. All return early if device removal is detected.

## Dependencies
Dependencies include MT7601U register accessors, device state bits, kernel delay functions, and error logging.

## Integration Points
Initialization, MAC start/stop, EFUSE access, and other hardware setup paths use these helpers to synchronize with device state.

## Risks
Timeout constants are caller-defined and can be too short for slow hardware or too long for failure paths. Polling removed devices must return quickly to avoid USB errors after unplug.

## Test/Build Signals
Runtime signals include successful ASIC-ready detection and absence of "Time out with reg" errors during probe, start, channel changes, and stop.
