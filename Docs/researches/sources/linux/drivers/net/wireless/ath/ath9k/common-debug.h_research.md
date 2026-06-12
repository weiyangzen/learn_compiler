# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-debug.h

## Purpose
`common-debug.h` defines shared ath9k RX debug statistics and conditionally declares debugfs/stat APIs or no-op stubs.

## Important APIs/Data Structures
- `struct ath_rx_stats` contains RX packet/byte totals, CRC/decrypt/PHY/MIC/delimiter/decrypt-busy counters, per-PHY-error histogram, length/OOM/rate/fragment errors, beacon/fragment counters, and spectral counters.
- Under `CONFIG_ATH9K_COMMON_DEBUG`, it declares EEPROM debugfs creation, RX statistic update, receive counter file creation, and PHY-error file creation helpers.
- Without that config, inline stubs preserve call sites with no runtime effect.

## Control Flow
- Compile-time control flow is driven by `CONFIG_ATH9K_COMMON_DEBUG`; the header either exposes real functions or empty inline replacements.

## Dependencies
- Needs ath9k RX status and PHY error constants from surrounding includes.
- Implemented by `common-debug.c` when enabled.

## Integration Points
- Embedded in `struct ath_stats` from `debug.h`.
- Used by RX receive paths, debugfs setup, spectral processing, and ethtool stat export.

## Risks
- Counter field changes require coordinated updates to debugfs readers and ethtool export.
- Stub behavior can hide diagnostics in builds without common debug enabled.
- Unsynchronized counters are acceptable for diagnostics but not for exact accounting.

## Test/Build Signals
- Build matrix should cover both enabled and disabled `CONFIG_ATH9K_COMMON_DEBUG`.
- Runtime signals are RX debugfs files and changing counters under traffic and PHY error conditions.
