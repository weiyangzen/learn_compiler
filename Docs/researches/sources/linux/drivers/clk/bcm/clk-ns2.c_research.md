# Research: sources/linux/drivers/clk/bcm/clk-ns2.c

## Purpose
Describes the Broadcom NS2 iProc PLL topology using static register maps and `CLK_OF_DECLARE` init hooks. It is glue code: no PLL algorithm lives here, only hardware descriptions for four NS2 PLL providers.

## Important APIs/Data Structures
- Local descriptor macros such as `REG_VAL`, `AON_VAL`, `RESET_VAL`, `DF_VAL`, `VCO_CTRL_VAL`, and `ENABLE_VAL`.
- Four `iproc_pll_ctrl` tables: `genpll_scr`, `genpll_sw`, `lcpll_ddr`, and `lcpll_ports`.
- Four arrays of `iproc_clk_ctrl` leaf descriptors, one per PLL.
- Init hooks `ns2_genpll_scr_clk_init()`, `ns2_genpll_sw_clk_init()`, `ns2_lcpll_ddr_clk_init()`, and `ns2_lcpll_ports_clk_init()`.

## Control Flow
Each `CLK_OF_DECLARE` compatible string routes early DT init to a tiny wrapper that calls `iproc_pll_clk_setup()` with the matching PLL control block and leaf clock table. The actual provider registration, MMIO mapping, and rate logic are delegated to `clk-iproc-pll.c`.

## Dependencies
- `dt-bindings/clock/bcm-ns2.h` for channel indices.
- `clk-iproc.h` for descriptor types and setup prototype.
- Early DT init infrastructure via `CLK_OF_DECLARE`.

## Integration Points
- Exposes four independent clock providers keyed by `brcm,ns2-genpll-scr`, `brcm,ns2-genpll-sw`, `brcm,ns2-lcpll-ddr`, and `brcm,ns2-lcpll-ports`.
- Encodes NS2-specific register offsets, always-on flags, and split status/control semantics for the generic iProc driver.

## Risks
- Comments note that `bypass_shift` is undefined on NS2 and forced to zero because the generic code does not currently use it; future generic behavior changes could invalidate that assumption.
- The channel arrays are sparse and index by DT binding values, so incorrect enum use would misalign output names and hardware channels.

## Test/Build Signals
- Build signal is successful compilation against `bcm-ns2.h` and `clk-iproc.h`.
- Runtime signal is that each compatible string should instantiate an `of_clk` provider through the shared setup routine.
- No dedicated tests exist in this file.
