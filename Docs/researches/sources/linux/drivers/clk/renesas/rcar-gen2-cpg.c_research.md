# Research: sources/linux/drivers/clk/renesas/rcar-gen2-cpg.c

## Purpose
Implements the R-Car Gen2-specific clock registration logic used by the generic Renesas CPG/MSSR framework. It mixes custom clock implementations for Z, RCAN, and ADSP with a switch-based factory that interprets `cpg_core_clk` type codes and PLL/mode configuration captured during init.

## Important APIs and Data Structures
- Local register definitions such as `CPG_FRQCRB`, `CPG_PLL0CR`, `CPG_FRQCRC`, `CPG_ADSPCKCR`, and `CPG_RCANCKCR` drive hardware access.
- `struct cpg_z_clk` is a custom adjustable-rate clock that writes FRQCRC and kicks FRQCRB.
- `cpg_rcan_clk_register()` and `cpg_adsp_clk_register()` build composite clocks using fixed-factor or divider plus gate components.
- `cpg_sdh_div_table` and `cpg_sd01_div_table` encode Gen2 SD/SDHI divider values.
- `cpg_pll_config`, `cpg_pll0_div`, `cpg_mode`, and `cpg_quirks` are init-time globals that parameterize later clock registration.

## Control Flow
- `rcar_gen2_cpg_init()` stores board/SoC-specific PLL config, PLL0 divisor, mode pins, and optional quirks from `soc_device_match()`.
- `rcar_gen2_cpg_clk_register()` is the main dispatcher. It fetches the parent clock, switches on `core->type`, and either returns a custom clock instance or computes a fixed-factor/divider registration.
- PLL0 can be derived either from static config or by reading `PLL0CR` when `pll0_mult` is zero.
- SD0/SD1 registration can skip the first divider-table entry on affected SoCs via the `SD_SKIP_FIRST` quirk.
- The Z clock supports runtime rate changes by programming FRQCRC and polling the KICK bit in FRQCRB.

## Dependencies
- Uses `renesas-cpg-mssr.h` for the generic core-clock descriptor model.
- Relies on `<linux/sys_soc.h>` for SoC revision matching and quirk selection.
- Uses common clock framework composite and custom `clk_ops` APIs.

## Integration Points
- Exported functions: `rcar_gen2_cpg_clk_register()` and `rcar_gen2_cpg_init()`.
- Consumed through the generic Renesas CPG/MSSR driver path, which passes in `struct cpg_mssr_pub`.
- Quirk matching currently targets `r8a77470` to alter SD divider interpretation.

## Risks
- The quirk model is narrow and SoC-specific; missing a required quirk produces subtle SD clock errors.
- The Z-clock `set_rate()` loop uses an empirically chosen timeout rather than a documented hardware bound.
- Several custom constructors allocate small objects manually and depend on the clock framework for lifetime after successful registration.

## Test and Build Signals
- Build signals include exported init/register functions and the SoC quirk table.
- Runtime checks should cover PLL0 derivation on both configured and register-read paths, SD divider behavior on quirked SoCs, Z-clock transitions, and RCAN/ADSP composite gates.
- Debug logging from `rcar_gen2_cpg_init()` can help confirm mode/quirk selection during bring-up.
