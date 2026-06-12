# Research: sources/linux/drivers/clk/renesas/rcar-gen3-cpg.c

## Purpose
Implements the R-Car Gen3 clock registration layer on top of the generic Renesas CPG/MSSR framework. It adds custom runtime-programmable PLL and Z/ZG clocks, mode-pin dependent parent selection, RPC/RPCD2 integration through shared helpers, and a small SoC quirk mechanism around `RCKCR`.

## Important APIs and Data Structures
- `struct cpg_pll_clk` models PLL0/PLL2 clocks whose multipliers can be updated dynamically.
- `struct cpg_z_clk` models Z and ZG clocks driven by FRQCR fields and a KICK register.
- `cpg_pll_clk_register()`, `cpg_z_clk_register()`, and `cpg_zg_clk_register()` are the main custom constructors.
- `cpg_rpcsrc_div_table` supports the RPC source divider case.
- Init-time globals `cpg_pll_config`, `cpg_clk_extalr`, `cpg_mode`, and `cpg_quirks` guide later registration behavior.
- `cpg_quirks_match[]` currently flags the `r8a7796 ES1.0` manual `RCKCR.CKSEL` behavior.

## Control Flow
- `rcar_gen3_cpg_init()` captures boot configuration and quirk state.
- `rcar_gen3_cpg_clk_register()` fetches the parent and dispatches by `core->type`.
- Fixed-factor cases derive multipliers/dividers from stored PLL config or direct register reads.
- PLL0 and PLL2 become custom runtime-settable PLL clocks.
- `CLK_TYPE_GEN3_R` either follows a quirk path that programs `RCKCR` explicitly with a suspend/resume notifier, or uses `MD28` mode-pin selection.
- `MDSEL` and `RCKSEL` cases switch parent/divider pairs according to mode pins or `RCKCR`.
- `RPC`, `RPCD2`, `SDH`, and `SD` delegate to helpers from `rcar-cpg-lib.c`.

## Dependencies
- Depends on `renesas-cpg-mssr.h`, `rcar-cpg-lib.h`, and `rcar-gen3-cpg.h`.
- Uses SoC revision matching via `<linux/sys_soc.h>`.
- Relies on the shared notifier and composite clock helpers from `rcar-cpg-lib.c`.

## Integration Points
- Exported functions: `rcar_gen3_cpg_clk_register()` and `rcar_gen3_cpg_init()`.
- Intended to be called by the generic Renesas CPG/MSSR framework with `struct cpg_mssr_pub`.
- Shared helper integration is strongest around suspend/resume-safe SDH and RPC clocks.

## Risks
- The PLL and Z custom clocks both use polling loops with empirical timeout values, so pathological hardware timing could still fail.
- `RCKCR` quirk handling is revision-specific and writes hardware state during registration; incorrect detection would misselect the R clock parent.
- Multiple clock types pack alternate parent IDs into high bits of `core->parent`, which is compact but error-prone.

## Test and Build Signals
- Build signals include exported init/register functions, the quirk table, and several custom `clk_ops`.
- Runtime validation should prioritize PLL0/PLL2 rate changes, Z/ZG clock transitions, R clock parent selection on quirked silicon, and suspend/resume restoration for SDH/RPC registers.
- Debug output from init is useful for confirming the selected quirk path.
