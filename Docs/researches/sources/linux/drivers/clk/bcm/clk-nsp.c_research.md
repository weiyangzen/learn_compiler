# Research: sources/linux/drivers/clk/bcm/clk-nsp.c

## Purpose
Provides Broadcom NSP-specific clock topology data for the generic iProc PLL driver. It defines one ARM PLL setup hook and two PLL providers with their leaf clocks.

## Important APIs/Data Structures
- Descriptor macros mirroring other iProc glue files.
- `nsp_armpll_init()` calling `iproc_armpll_setup()`.
- `iproc_pll_ctrl` tables for `genpll` and `lcpll0`.
- Matching `iproc_clk_ctrl` arrays `genpll_clk[]` and `lcpll0_clk[]`.
- `CLK_OF_DECLARE` registrations for `brcm,nsp-armpll`, `brcm,nsp-genpll`, and `brcm,nsp-lcpll0`.

## Control Flow
Boot-time DT matching invokes one of three wrappers. The ARM PLL wrapper delegates to `iproc_armpll_setup()`, while the other two wrappers call `iproc_pll_clk_setup()` with NSP-specific register layouts. After that handoff, all registration and runtime logic lives in the shared implementation.

## Dependencies
- `dt-bindings/clock/bcm-nsp.h` for exported channel numbering.
- `clk-iproc.h` and the common iProc implementation.
- DT early clock declaration infrastructure.

## Integration Points
- Supplies NSP register maps for embedded power-control PLLs with fractional NDIV support.
- Makes NSP clock outputs available to downstream consumers through `of_clk` providers built by shared code.

## Risks
- This file relies entirely on the correctness of hard-coded offsets and flag combinations; there is no local validation.
- AON flags on most leaves suppress runtime disable and make power assumptions part of static data rather than policy logic.

## Test/Build Signals
- No local tests.
- Build signal is successful linkage against `iproc_armpll_setup()` and `iproc_pll_clk_setup()`.
- Runtime signal is successful early registration for the three compatible strings.
