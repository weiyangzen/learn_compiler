# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00lib.h

## Purpose
`rt2x00lib.h` is the internal generic-library header for rt2x00. It declares shared rates, radio lifecycle helpers, configuration wrappers, queue helpers, link tuning/watchdog helpers, firmware/debug/crypto/LED conditional APIs, and rfkill polling helpers.

## Important APIs/Data Structures
`struct rt2x00_rate` describes supported CCK/OFDM rates with bitrate, ratemask, PLCP, and MCS values. Helpers include `rt2x00_get_rate()`, `RATE_MCS()`, and `rt2x00_get_rate_mcs()`. The header declares queue allocation/alignment/beacon/index/init/free APIs, link tuner/watchdog APIs, firmware load/free APIs, debug register/update APIs, crypto descriptor/frame helpers, rfkill register/unregister wrappers, and LED register/update/suspend/resume functions or stubs depending on config.

## Control Flow
Common C files include this header to call generic helpers without depending on optional subsystem implementation details. Conditional compilation provides no-op stubs when firmware, debugfs, crypto, or LED support is disabled, allowing callers to remain simple.

## Dependencies
The header depends on `rt2x00.h` definitions, mac80211/skb structures, queue descriptors, cipher/rate enums, and kernel config symbols. It is paired with implementations in files such as `rt2x00dev.c`, `rt2x00config.c`, `rt2x00firmware.c`, `rt2x00debug.c`, `rt2x00crypto.c`, `rt2x00leds.c`, and `rt2x00link.c`.

## Integration Points
Bus drivers and mac80211 callbacks rely on this API for lifecycle and queue operations. Optional subsystem stubs let the same driver code integrate cleanly across different kernel configurations. RFKill helpers bridge device capability flags to wiphy polling.

## Risks
Prototype changes affect many rt2x00 modules. No-op stubs can hide feature absence, so runtime behavior differs by config even though call sites compile. Rate table indexing masks `hw_value` with `0xff`; invalid high-level rate values can still index the fixed table incorrectly if not controlled by callers.

## Test/Build Signals
Build matrix should include configs with firmware/debugfs/crypto/LED enabled and disabled. Runtime signals include correct rate registration, queue setup/teardown, beacon update paths, link tuning scheduling, firmware loading only when required, and optional features becoming active only when configured.
