# Research: sources/linux/drivers/net/wireless/ath/ath.h

## Purpose
This header defines shared Atheros wireless driver infrastructure: common device state, key-cache abstractions, regulatory state, register operation callbacks, power-save callbacks, debugging levels, logging helpers, and exported common helper declarations.

## Important APIs/Data Structures
- `ATH_KEYMAX` defines the maximum key-cache entries handled by common code.
- `struct ath_ani` and `struct ath_cycle_counters` track calibration/noise-immunity timing and hardware cycle counters.
- `enum ath_device_state`, `enum ath_op_flags`, and `enum ath_bus_type` capture common driver state, operation flags, and bus type.
- `struct ath_regulatory` stores country, DFS region, power limit, and regulatory domain mapping.
- `struct ath_keyval`, `enum ath_cipher`, and `enum ath_crypt_caps` describe common hardware crypto material and capabilities.
- `struct ath_ops`, `struct ath_bus_ops`, and `struct ath_ps_ops` abstract register access, bus hooks, and power-save wake/restore.
- `struct ath_common` is the shared state block embedded or referenced by ath-family drivers.
- Logging helpers include `ath_printk()` and level-specific macros, with `ath_dbg()` conditional on `CONFIG_ATH_DEBUG`.

## Control Flow
There is no standalone control flow. Driver code initializes `ath_common`, supplies callbacks, invokes common helpers for RX buffer allocation, beacon matching, BSSID mask programming, key setup, cycle counter updates, and logging. Debug macros either emit masked logs or compile to no-op helpers depending on configuration.

## Dependencies
- Linux ethernet, skbuff, spinlock, and if_ether headers.
- mac80211 and cfg80211 types, including `ieee80211_hw`, vif/sta/key configuration, supported bands, and nl80211 interface/DFS enums.
- Common implementation files built into `ath.o`.

## Integration Points
- Shared by ath-family drivers through `CONFIG_ATH_COMMON`.
- `ath/Makefile` links implementations for regulatory, hardware, key, DFS, debug, and trace support.
- Per-driver code supplies `ath_ops`/bus/power callbacks and uses common logging/debug categories.

## Risks
- `struct ath_common` is a cross-driver contract; layout or semantic changes can affect many ath drivers.
- Key-cache bitmaps are sized to `ATH_KEYMAX`; hardware with larger caches would need careful extension.
- Debug behavior differs substantially with `CONFIG_ATH_DEBUG`, including warning macros becoming no-ops.
- `ath_bus_type_to_string()` indexes an external string table and assumes valid enum values.

## Test/Build Signals
- Build signals include all ath drivers that select `ATH_COMMON`, plus debug and non-debug configurations.
- Runtime signals include successful key configuration/deletion, regulatory setup, debug logging, cycle counter accounting, and no invalid bus/op flag use.
