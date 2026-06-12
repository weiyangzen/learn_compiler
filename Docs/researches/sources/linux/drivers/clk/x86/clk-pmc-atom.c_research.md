# Research: sources/linux/drivers/clk/x86/clk-pmc-atom.c

## Purpose
This file models Intel Atom PMC platform clocks as mux/gate clocks backed by PMC registers and also creates fixed-rate parent clocks and clkdev lookups.

## Important APIs/Data Structures
- `struct clk_plt` is the runtime PMC platform clock object with register pointer and lock.
- `struct clk_plt_fixed` wraps fixed-rate parent clocks plus clkdev lookup state.
- `struct clk_plt_data` owns all parent clocks, platform clocks, and special `mclk` / `ether_clk` lookups.
- Helper functions translate register encoding to parent index and enable state.
- `plt_clk_probe()` is the main orchestration point.

## Control Flow
- Probe reads platform data describing parent clocks and PMC MMIO base.
- It registers all fixed-rate parents first, duplicating parent names for framework registration.
- It then registers `PMC_CLK_NUM` mux/gate clocks, followed by special clkdev aliases for clock 3 (`mclk`) and clock 4 (`ether_clk`).
- Remove drops the aliases and unregisters the generated clocks and parents.

## Dependencies
- Depends on Intel PMC Atom platform data, common clock framework, clkdev, and MMIO register access.

## Integration Points
- Exposes named PMC platform clocks like `pmc_plt_clk_<id>` as well as aliases used by specific clients.
- Tied to platform data from the PMC Atom support stack rather than DT.

## Risks
- The code manually allocates and frees parent-name arrays, so partial-failure cleanup is complex.
- Whether a clock is marked `CLK_IS_CRITICAL` depends on firmware leaving it enabled at probe time, which bakes boot state into Linux policy.

## Test/Build Signals
- Build success requires `CONFIG_X86_INTEL_LPSS`.
- Runtime signals are successful registration of all `PMC_CLK_NUM` clocks and valid lookup of `mclk` / `ether_clk`.
