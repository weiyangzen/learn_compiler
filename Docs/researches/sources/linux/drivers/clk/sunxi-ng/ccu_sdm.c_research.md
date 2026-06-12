# Research: sources/linux/drivers/clk/sunxi-ng/ccu_sdm.c

## Purpose
This file provides helper routines for sigma-delta modulated PLL outputs in the SUNXI CCU subsystem, primarily to support specific audio-related rates described by lookup tables.

## Important APIs/Data Structures
- `ccu_sdm_helper_is_enabled()`, `enable()`, and `disable()` manage the PLL SDM enable bits and tuning-register enable bit.
- `ccu_sdm_helper_has_rate()` checks whether a requested rate is represented in the SDM table.
- `ccu_sdm_helper_read_rate()` matches the current tuning-register pattern plus M/N factors to a known output rate.
- `ccu_sdm_helper_get_factors()` returns the required M/N factors for a table entry.

## Control Flow
- All helpers first check `CCU_FEATURE_SIGMA_DELTA_MOD`.
- Enable writes the pattern selected by `rate`, then enables the tuning register bit and the PLL SDM bit under the shared lock.
- Disable clears the PLL SDM bit and tuning-register enable bit.
- Read-rate cannot derive the output analytically; it only succeeds when the current pattern and factors match a known table entry.

## Dependencies
- Linux clock-provider, MMIO, and spinlock helpers.
- Local `ccu_sdm.h`.

## Integration Points
- Used by `ccu_nm.c` for PLLs declared with sigma-delta capability.
- SoC-specific PLL declarations supply the SDM lookup tables.

## Risks
- The implementation is explicitly table-driven because the underlying analog behavior is not derived in code.
- Unknown patterns return `0`, which can make unsupported live configurations look like a failed read rather than a distinct state.

## Test/Build Signals
- Build signal is exported helper symbols in namespace `SUNXI_CCU`.
- Runtime signals are successful recognition/programming of known SDM audio rates and correct factor lookup for matching table entries.
