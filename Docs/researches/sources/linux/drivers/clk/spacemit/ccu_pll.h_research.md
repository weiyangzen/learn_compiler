# Research: sources/linux/drivers/clk/spacemit/ccu_pll.h

## Purpose
This header defines the data model and construction macros for SpacemiT PLL and PLLA clocks. It turns rate-table entries and register offsets into statically initialized `struct ccu_pll` objects consumed by `ccu_pll.c`.

## Important APIs/Data Structures
`struct ccu_pll_rate_tbl` stores the software-visible rate and the register image needed to achieve it, while `struct ccu_pll_config` adds the lock-register metadata. `CCU_PLL_DEFINE` and `CCU_PLLA_DEFINE` create concrete clocks through `CCU_PLL_X_DEFINE`, and `hw_to_ccu_pll()` provides the downcast from `clk_hw` to `struct ccu_pll`.

## Control Flow
This header is declarative, but it determines runtime behavior by choosing whether a clock uses `spacemit_ccu_pll_ops` or `spacemit_ccu_plla_ops` and by embedding the exact register offsets that the ops implementation later reads and writes.

## Dependencies
It depends on Linux clock-provider types and `ccu_common.h`. Link-time consumers also require the exported ops tables from `ccu_pll.c`.

## Integration Points
The SoC topology files declare per-PLL rate tables with `CCU_PLL_RATE` or `CCU_PLLA_RATE`, then wrap them with `CCU_PLL_DEFINE` or `CCU_PLLA_DEFINE` to expose named roots such as `pll1` or `pll6`. The common probe path treats these objects uniformly through the shared `struct ccu_common` embedding.

## Risks
The macros assume parent index `0` for all PLLs and encode the register layout directly into static initializers, so mistakes are hard to spot without hardware knowledge. Because supported output rates are strictly table-driven, missing entries are equivalent to unsupported hardware states.

## Test/Build Signals
This header has compile-time significance rather than standalone runtime behavior. Reliable signals are successful macro expansion in the SoC files and clean runtime operation of the resulting PLL objects through `spacemit_ccu_pll_ops` and `spacemit_ccu_plla_ops`.
