# Research: sources/linux/drivers/clk/spacemit/ccu_ddn.h

## Purpose
This header defines the data structure and construction macros for SpacemiT DDN clocks. It is the declarative counterpart to the DDN `clk_ops` implementation in `ccu_ddn.c`.

## Important APIs/Data Structures
`struct ccu_ddn` extends `struct ccu_common` with numerator and denominator masks, shifts, and a `pre_div` term. `CCU_DDN_DEFINE` builds a static DDN clock object with all field metadata and a `CLK_HW_INIT_HW` initializer targeting `spacemit_ccu_ddn_ops`, while `hw_to_ccu_ddn()` performs the type-safe downcast from `clk_hw`.

## Control Flow
There is no direct executable path here. The macro-generated initializers prepare the metadata that `ccu_ddn.c` consumes at runtime to round, recalculate, and set rates.

## Dependencies
The header depends on Linux bit helpers, Linux clock-provider types, and `ccu_common.h`. All DDN users also require the exported ops object from `ccu_ddn.c`.

## Integration Points
K1 and K3 instantiate concrete DDN clocks via `CCU_DDN_DEFINE`, embedding parent relationships and register layouts directly in their SoC topology files. Because the parent is expressed as `&_parent.common.hw`, only SpacemiT-local clock objects fit this macro pattern.

## Risks
`CCU_DDN_DEFINE` hard-codes mask generation from shift and width arguments, so an off-by-one in those arguments changes both software rounding and hardware programming. The macro also assumes the parent clock object follows the SpacemiT `common` embedding convention; reusing it with a different clock type is unsafe.

## Test/Build Signals
As a header, its signals are compile-time: successful macro expansion, correct structure initialization, and no type errors in SoC files. Runtime validation depends on DDN-backed clock registration and correct rate programming through `spacemit_ccu_ddn_ops`.
