# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-a33.c

## Purpose
This file implements the CCU driver for the Allwinner A33 SoC. It is structurally similar to the A23 driver but adds A33-specific blocks such as `pll-ddr1`, extra reset coverage, an additional audio-derived export, and notifier support to make CPU PLL rate changes safer.

## Important APIs/Data Structures
- Most clocks are defined with `SUNXI_CCU_*` macros; notable direct structures include `pll_cpux_clk` and `struct ccu_mult pll_ddr1_clk`.
- `sun8i_a33_hw_clks` exports the A33 clock tree using the shared indices from `ccu-sun8i-a23-a33.h`.
- `sun8i_a33_ccu_resets[]` adds A33-specific reset lines such as `RST_BUS_SS` and `RST_BUS_SAT`.
- `sun8i_a33_ccu_desc` packages the registration data for the generic probe helper.
- `struct ccu_pll_nb sun8i_a33_pll_cpu_nb` and `struct ccu_mux_nb sun8i_a33_cpu_nb` add CPU PLL gating and temporary oscillator reparenting during rate changes.

## Control Flow
- Static initialization defines PLLs, buses, gates, module clocks, export tables, reset maps, and notifier helper objects.
- `sun8i_a33_ccu_probe()` maps the MMIO resource, forces the audio PLL 1x divider to `1`, and forces the MIPI PLL into MIPI mode.
- After `devm_sunxi_ccu_probe()` succeeds, probe registers a PLL notifier that gates/ungates the CPU PLL around rate changes and a mux notifier that reparents CPU to the 24 MHz oscillator during those changes.
- OF matching uses a single compatible entry, `allwinner,sun8i-a33-ccu`.

## Dependencies
- Linux clock/provider, MMIO, platform-driver, and module support.
- sunxi-ng helper headers for common clock primitives and reset control.
- Shared local index definitions from `ccu-sun8i-a23-a33.h`.

## Integration Points
- Exposes a clock/reset provider for A33 DT consumers.
- The notifier setup integrates with CPU clock-rate changes more deeply than the A23 version.
- Exported clocks feed USB, memory, display, multimedia, audio, GPU, and bus clients.
- Reset tables are consumed by peripheral drivers using the reset-controller interface.

## Risks
- The file shares the A23/A33 numbering contract but has implementation differences; any addition must preserve the shared ABI while still matching the A33 hardware.
- Probe-time force-programming of audio and MIPI PLL modes must stay consistent with the static clock model.
- CPU notifier state is duplicated manually from `pll_cpux_clk`; if the PLL definition changes and the notifier copy is not kept in sync, rate-change behavior can diverge from intent.
- The same general risk around unsupported PLL modes and rate/name mismatches applies here as in the A23 driver.

## Test/Build Signals
- Build signals include correct compilation of the A33-specific exports such as `CLK_AC_DIG_4X`, the extra reset lines, and notifier objects.
- Runtime signals include successful resource mapping, PLL fixups, generic CCU registration, and successful notifier registration.
- Functional validation would focus on CPU rate transitions in addition to ordinary consumer clock acquisition and reset control.

