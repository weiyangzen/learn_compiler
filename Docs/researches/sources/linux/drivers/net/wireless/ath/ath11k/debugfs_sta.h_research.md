# Research: sources/linux/drivers/net/wireless/ath/ath11k/debugfs_sta.h

## Purpose

`debugfs_sta.h` declares the per-station debugfs interface for ath11k and provides compile-time stubs when debugfs support is disabled. It lets the rest of the driver call station debugfs setup and TX statistics update hooks without scattering `CONFIG_ATH11K_DEBUGFS` conditionals through datapath or mac80211 integration code.

## Important APIs And Data Structures

- `ath11k_debugfs_sta_op_add()` is the station debugfs registration hook. It accepts `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_sta`, and the station debugfs `struct dentry`.
- `ath11k_debugfs_sta_add_tx_stats()` updates extended per-peer TX counters for a `struct ath11k_sta` using a `struct ath11k_per_peer_tx_stats` record and legacy rate index.
- `ath11k_debugfs_sta_update_txcompl()` updates debugfs-visible TX completion state from `struct hal_tx_status`.
- The header includes `<net/mac80211.h>`, `core.h`, and `hal_tx.h` so the prototypes have complete type visibility.

## Control Flow

There is no runtime logic when `CONFIG_ATH11K_DEBUGFS` is enabled beyond exposing external function declarations implemented in `debugfs_sta.c`. When debugfs is disabled, `ath11k_debugfs_sta_op_add` is defined as `NULL`, and the TX stats/TX completion helpers are static inline no-ops. That allows registration tables or call sites to compile while avoiding debugfs behavior.

## Dependencies

- Depends on mac80211 for station/vif/hardware debugfs callback types.
- Depends on ath11k core station and device structures through `core.h`.
- Depends on HAL TX completion status through `hal_tx.h`.
- The enabled path depends on `debugfs_sta.c`; the disabled path has no runtime dependencies.

## Integration Points

- mac80211-facing ath11k code can assign `ath11k_debugfs_sta_op_add` as a station debugfs callback only when the symbol is non-NULL.
- Datapath TX completion and peer stats code can call the update helpers unconditionally; the header absorbs the debugfs build option.
- The header is the public boundary between debug-only station instrumentation and normal driver datapath/control code.

## Risks

- Defining `ath11k_debugfs_sta_op_add` as a macro `NULL` means call sites must treat it as a function pointer value, not as a callable function, when debugfs is disabled.
- The no-op stubs hide debugfs-disabled behavior at compile time; tests that only build without debugfs will not exercise any station debugfs logic.
- Type exposure through `core.h` can increase include coupling, but the prototypes require ath11k-specific types.

## Test And Build Signals

- Build with `CONFIG_ATH11K_DEBUGFS=y` should resolve all three declarations from `debugfs_sta.c`.
- Build with `CONFIG_ATH11K_DEBUGFS=n` should compile call sites with the NULL callback and no-op inline helpers.
- A useful compile check is to ensure datapath TX completion code does not need its own preprocessor guards around these helpers.
