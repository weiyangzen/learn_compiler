# Research: sources/linux/drivers/clk/sunxi-ng/ccu_sdm.h

## Purpose
This header defines the lookup-table metadata and helper API for sigma-delta modulated SUNXI CCU PLLs.

## Important APIs/Data Structures
- `struct ccu_sdm_setting` maps a target `rate` to a raw `pattern` plus the effective `m` and `n` factors associated with that pattern.
- `struct ccu_sdm_internal` stores the table pointer, size, enable bits, and tuning-register offset.
- `_SUNXI_CCU_SDM(...)` initializes the structure from a compile-time table.
- Declares the enable/disable/query/read/factor helper API implemented in `ccu_sdm.c`.

## Control Flow
- No runtime flow exists here.
- The metadata is embedded into `struct ccu_nm` instances and interpreted by `ccu_sdm.c`.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`.

## Integration Points
- Included by `ccu_nm.h` and used by SoC-specific PLL declarations that support SDM.

## Risks
- The comments explicitly note that the raw tuning pattern semantics are not understood and are copied from vendor behavior, so maintainability is table-driven rather than formula-driven.

## Test/Build Signals
- Build signal is successful use of `_SUNXI_CCU_SDM` in PLL declarations and helper linkage from `ccu_nm.c`.
- Runtime signal is indirect through correct SDM PLL operation.
