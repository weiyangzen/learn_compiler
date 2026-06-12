# Research: sources/linux/drivers/clk/st/clkgen-pll.c

## Purpose
This file implements ST ClockGen PLL support for multiple PLL families and their output dividers. It handles PLL enable/disable, lock polling, rate calculation, optional reprogramming, and OF-time registration of PLL plus ODF outputs.

## Important APIs/Data Structures
`struct clkgen_pll_data` describes register fields, ODF layout, switching behavior, and which `clk_ops` variant a PLL uses. `struct clkgen_pll` is the runtime clock object, and `struct stm_pll` is the temporary parameter container for rate computation. Key constructors are `clkgen_pll_register()` and `clkgen_odf_register()`.

## Control Flow
Runtime flow is split by PLL family. The 3200C32 and 4600C28 paths each implement parameter search, recalc, determine, and optional set-rate logic. `clkgen_c32_pll_setup()` performs OF registration: get parent name, map register base, register the PLL clock, then register each output divider/gate as a composite child and expose a onecell provider. Several `CLK_OF_DECLARE()` wrappers select different data tables and naming schemes.

## Dependencies
The file depends on `clkgen.h` register helpers, OF/MMIO helpers, generic gate/divider/composite clock registration, and `linux/iopoll.h` for lock polling.

## Integration Points
Integration is entirely through OF compatibles like `st,clkgen-pll0`, `st,clkgen-pll1-c0`, `st,stih407-clkgen-plla9`, and `st,stih418-clkgen-plla9`. ODF outputs are either named by built-in tables or by `clock-output-names`.

## Risks
Rate programming disables and re-enables PLLs, so incorrect formulas or field definitions can cause transient loss of clocking. The error path in setup is light and the file is sensitive to lock behavior, parent-rate assumptions, and correct ODF indexing. Because critical clocks can be inferred from DT, a bad name or index can expose the wrong output as safe to gate.

## Test/Build Signals
Key signals are successful `CLK_OF_DECLARE()` execution, stable lock polling, accurate recalc results for both PLL families, and correct registration of the expected number of ODF outputs per compatible.
