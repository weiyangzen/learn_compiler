# Research: sources/linux/net/atm/atm_misc.c

## Purpose
`atm_misc.c` provides small shared helper functions for ATM drivers and core code: receive-buffer accounting, traffic parameter PCR selection, and SONET statistic copying/subtraction.

## Important APIs and Data Structures
Exported APIs are `atm_charge()`, `atm_alloc_charge()`, `atm_pcr_goal()`, `sonet_copy_stats()`, and `sonet_subtract_stats()`. The functions operate on `struct atm_vcc`, `struct atm_trafprm`, `struct k_sonet_stats`, and `struct sonet_stats`.

## Control Flow
`atm_charge()` forcibly charges receive memory to a VCC socket, checks `sk_rcvbuf`, and either accepts the charge or returns it and increments `rx_drop`. `atm_alloc_charge()` performs a guessed truesize charge before allocation, adjusts the charge to actual skb truesize on success, and rolls back on failure.

`atm_pcr_goal()` encodes ATM peak cell rate selection rules: return negative values when the driver should round down, positive values when it should round up, and zero when maximum bandwidth should be used. SONET helpers expand `__SONET_ITEMS` macros to copy atomic counters into userspace-style stats or subtract previously read values.

## Dependencies
The file depends on ATM device/socket accounting helpers, sk_buff allocation, atomics, errno definitions, and SONET statistic macro definitions.

## Integration Points
ATM drivers can call these exported symbols for consistent receive memory accounting and PCR target interpretation. Core or driver statistics paths can use SONET helpers when reporting or clearing counters.

## Risks
Receive accounting must remain balanced. Charging before allocation avoids overcommit but depends on accurate rollback on allocation failure. `atm_pcr_goal()` returns signed semantic values, so callers must interpret sign correctly.

## Test and Build Signals
Build signals require `CONFIG_ATM` and exported symbol resolution for drivers. Runtime tests should cover receive buffer limit enforcement, `rx_drop` increments, skb allocation success/failure accounting, PCR rule cases, and SONET stat read/subtract behavior.
