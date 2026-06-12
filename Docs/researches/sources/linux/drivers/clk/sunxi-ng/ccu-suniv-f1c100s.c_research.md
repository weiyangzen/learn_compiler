# Research: sources/linux/drivers/clk/sunxi-ng/ccu-suniv-f1c100s.c

## Purpose
This file implements the F1C100s CCU description and probe driver. It defines the SoC clock tree, reset mappings, and special notifier-based handling for safe CPU PLL rate changes.

## Important APIs/Data Structures
- Declares PLL, mux, divider, gate, phase, and MMC clocks through the standard `SUNXI_CCU_*` macros and CCU structs.
- `suniv_ccu_clks[]`, `suniv_hw_clks`, and `suniv_ccu_resets[]` define exported clocks and reset lines.
- `suniv_pll_cpu_nb` is a `struct ccu_pll_nb` used to gate/ungate the CPU PLL after rate changes.
- `suniv_cpu_nb` is a `struct ccu_mux_nb` used to temporarily reparent the CPU clock to the 24 MHz oscillator during PLL transitions.

## Control Flow
- Static declarations encode the whole F1C100s CCU register map.
- `suniv_f1c100s_ccu_probe()` maps registers, forces the PLL-audio 1x divider field to `4`, and registers the CCU with `devm_sunxi_ccu_probe()`.
- After registration it installs two notifiers: PLL notifier first, then CPU mux notifier on `pll_cpu_clk.common.hw.clk`.
- The comments make the intended sequence explicit: reparent CPU during PLL changes and gate/ungate PLL CPU after rate changes.

## Dependencies
- Linux clock/provider, platform, and MMIO APIs.
- Local CCU common/reset plus divider/gate/mux/PLL helper headers.
- F1C100s IDs from `ccu-suniv-f1c100s.h`.

## Integration Points
- Matches `allwinner,suniv-f1c100s-ccu`.
- Exports clocks/resets to the SoC and relies on the notifier mechanisms from `ccu_common.c` and `ccu_mux.c` for safe dynamic CPU frequency changes.

## Risks
- The notifier ordering matters; the code comments in `ccu_common.c` imply PLL notifiers must be registered first.
- Probe writes PLL audio divider bits unconditionally.
- CPU-rate-change safety depends on both notifier registrations succeeding and on the bypass parent index staying correct.

## Test/Build Signals
- Build signal is successful compilation with notifier support and all helper headers.
- Runtime signals are successful probe plus stable CPU clock transitions under rate changes.
- Regressions would likely appear as CPU instability during DVFS or audio clock mismatches.
