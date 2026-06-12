# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_rtt.h

## Purpose
`ar9003_rtt.h` declares the AR9003 radio retention table API and provides no-op inline fallbacks when `CONFIG_ATH9K_PCOEM` is disabled. It lets common reset/calibration code call RTT helpers without scattering compile-time conditionals.

## Important APIs/Data Structures
- Real prototypes under `CONFIG_ATH9K_PCOEM` are `ar9003_hw_rtt_enable`, `ar9003_hw_rtt_disable`, `ar9003_hw_rtt_set_mask`, `ar9003_hw_rtt_force_restore`, `ar9003_hw_rtt_load_hist`, `ar9003_hw_rtt_fill_hist`, `ar9003_hw_rtt_clear_hist`, and `ar9003_hw_rtt_restore`.
- Stub versions preserve the same signatures and return `false` for boolean operations when RTT support is absent.
- The API takes `struct ath_hw *` and, for restore, `struct ath9k_channel *`; concrete RTT state is stored outside this header in `ah->caldata`.

## Control Flow
- With `CONFIG_ATH9K_PCOEM`, callers link to the implementations in `ar9003_rtt.c`.
- Without `CONFIG_ATH9K_PCOEM`, all calls compile away to empty inline functions or false-returning inline helpers, so the caller's control flow naturally skips restore-dependent behavior.

## Dependencies
- Requires declarations for `struct ath_hw`, `struct ath9k_channel`, `u32`, and `bool` from including ath9k/kernel headers.
- The implementation depends on `ar9003_phy.h`, but this header intentionally only exposes the function contract.

## Integration Points
- Reset and calibration code can call these helpers unconditionally from a source perspective.
- `ar9003_hw_rtt_restore` is the key integration point for restoring retained radio calibration from channel calibration data after a reset/power event.
- The boolean return values tell callers whether a forced restore was performed or needed.

## Risks
- Behavior differs substantially by build option: without PCOEM support, all RTT work is silently skipped.
- Stub parity matters; if a prototype changes in the implementation but not the stub, one configuration can build while another fails.
- Callers must not assume `ar9003_hw_rtt_restore` has side effects unless the feature is compiled in and returns true.

## Test/Build Signals
- Compile with and without `CONFIG_ATH9K_PCOEM` to validate both the real implementation and stubs.
- Runtime validation is indirect and should check whether calibration restore behavior changes when the config option is enabled.
