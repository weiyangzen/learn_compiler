# Research: sources/linux/drivers/clk/spacemit/ccu_pll.c

## Purpose
This file implements the two PLL programming models used by SpacemiT CCUs: the regular PLL type and the PLLA variant. It turns SoC-provided rate tables into Linux `clk_ops` for enable/disable, rate selection, rate reporting, and initialization.

## Important APIs/Data Structures
The exported ops tables are `spacemit_ccu_pll_ops` and `spacemit_ccu_plla_ops`. Core state lives in `struct ccu_pll`, especially `config.rate_tbl`, `config.reg_lock`, and `config.mask_lock`, while `struct ccu_pll_rate_tbl` entries provide the exact register images for supported output rates.

## Control Flow
`determine_rate` chooses the nearest supported table entry, `set_rate` writes that table entry into the PLL registers, and `enable` asserts the enable bit before polling the separate lock-status regmap until the declared lock bit appears. `recalc_rate` reverses the process by reading register state, matching it against the rate table, and returning the corresponding software-visible rate; `init` seeds unknown hardware states with the first table entry.

## Dependencies
The file depends on `ccu_common.h`, `ccu_pll.h`, Linux clock-provider types, `regmap`, and the math helper `abs_diff()`. It also depends on the common probe layer to supply both the main regmap and, for PLL nodes, the lock-status regmap.

## Integration Points
K1 uses the regular PLL implementation, while K3 uses the PLLA variant with a separate enable bit in `SWCR2`. Topology files instantiate concrete PLL objects with `CCU_PLL_DEFINE` or `CCU_PLLA_DEFINE`, and `spacemit_ccu_probe()` registers them as ordinary OF clock providers.

## Risks
The software view is table-driven, so a PLL state not represented in `rate_tbl` produces a warning and a computed rate of zero even if hardware is otherwise functional. `init` also forcibly disables and reprograms an unknown PLL state to the first rate-table entry, which is safe only if the matched PLL really belongs to this driver and no firmware-owned rate must be preserved.

## Test/Build Signals
This file exports both ops tables in `CLK_SPACEMIT`. Runtime success is indicated by lock polling completing within `PLL_TIMEOUT_US`, `recalc_rate` finding table matches, and no WARNs about unknown PLL register states during boot or rate changes.
