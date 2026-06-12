# Research: sources/linux/drivers/clk/samsung/clk-exynos3250.c

## Purpose
This file implements Common Clock Framework support for the Samsung Exynos3250 SoC. It describes three related clock-provider areas:

- the main CMU, which includes top-level bus/peripheral clocks, PLLs, gate trees, and the CPU clock
- the DMC CMU, which provides memory-controller related PLL and divider wiring
- the ISP CMU, which is registered separately through a platform driver for image-signal-processor clocks

The file converts hardware register layouts into static Samsung clock tables and publishes them to the kernel through Samsung CMU registration helpers.

## Important APIs/Data Structures
- `struct samsung_cmu_info`: Aggregates the clock tables for each provider. There are separate descriptors for `cmu_info`, `dmc_cmu_info`, and `isp_cmu_info`.
- `struct samsung_pll_clock`: Used for APLL/MPLL/VPLL/UPLL in the main CMU and BPLL/EPLL in the DMC CMU.
- `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`, `struct samsung_fixed_factor_clock`: Static topology tables that describe source selection, rate division, gate control, and derived fixed factors.
- `struct samsung_cpu_clock` plus `struct exynos_cpuclk_cfg_data`: These define the ARM CPU clock and the divider settings associated with target frequencies. `e3250_armclk_d[]` is the frequency-to-divider policy table.
- `samsung_cmu_register_one(np, info)`: Main registration helper used by the Exynos3250 providers.
- `CLK_OF_DECLARE(...)`: Used to register the main CMU and DMC CMU early from device tree.
- `platform_driver_probe(...)`: Used for the ISP CMU because it comes up through a platform driver instead of `CLK_OF_DECLARE`.
- `exynos3_core_down_clock()`: Post-registration hardware setup that writes `PWR_CTRL1` and `PWR_CTRL2` to configure idle clock-down behavior for CPU cores.
- PLL rate tables:
  - `exynos3250_pll_rates[]`
  - `exynos3250_epll_rates[]`
  - `exynos3250_vpll_rates[]`
  These encode supported PLL parameter sets and therefore constrain rate selection behavior.

## Control Flow
The main CMU path is:

1. Register offsets and a save/restore register list (`exynos3250_cmu_clk_regs[]`) are defined.
2. Parent arrays (`PNAME`) describe the selectable source graph.
3. Fixed-factor clocks are defined, including a notable hardcoded `fin_pll` mapping to `xusbxti`.
4. Mux, divider, gate, PLL, and CPU clock tables describe the clock tree.
5. `cmu_info` aggregates those tables.
6. `exynos3250_cmu_init()` calls `samsung_cmu_register_one(np, &cmu_info)`.
7. If registration succeeds, the returned `samsung_clk_provider` context is used by `exynos3_core_down_clock(ctx->reg_base)` to program core idle clock-down registers.
8. `CLK_OF_DECLARE(exynos3250_cmu, "samsung,exynos3250-cmu", ...)` ensures this provider is registered early.

The DMC path is similar but smaller:

1. DMC-specific register offsets and `exynos3250_cmu_dmc_clk_regs[]` are defined.
2. DMC parent arrays, muxes, dividers, and PLLs are declared.
3. `dmc_cmu_info` aggregates them.
4. `exynos3250_cmu_dmc_init()` registers the provider through `samsung_cmu_register_one()`.
5. `CLK_OF_DECLARE(exynos3250_cmu_dmc, "samsung,exynos3250-cmu-dmc", ...)` makes it an early provider.

The ISP path differs:

1. ISP divider and gate tables are declared in-file.
2. `isp_cmu_info` references those tables and exports the ISP clock-ID count.
3. `exynos3250_cmu_isp_probe()` retrieves the OF node from the probed device and registers the ISP provider with `samsung_cmu_register_one()`.
4. `exynos3250_cmu_platform_init()` invokes `platform_driver_probe()` on a small platform driver whose match table contains `samsung,exynos3250-cmu-isp`.
5. `subsys_initcall()` schedules that probe during subsystem init.

Within the main and DMC providers, the logical clock graph is typical for Samsung CMUs: PLL outputs feed muxes, muxes feed dividers, and dividers or muxes feed gate clocks exposed to device consumers. The CPU clock path is special because it also carries frequency-specific divider reconfiguration data for rate transitions.

## Dependencies
- Linux and Samsung clock headers:
  - `linux/clk-provider.h`
  - local Samsung helpers from `clk.h`, `clk-cpu.h`, and `clk-pll.h`
- Device-tree binding IDs:
  - `dt-bindings/clock/exynos3250.h`
  These IDs define the exported clock namespace and drive macros such as `CLKS_NR_MAIN`, `CLKS_NR_DMC`, and `CLKS_NR_ISP`.
- Device tree and platform infrastructure:
  - `linux/mod_devicetable.h`
  - `linux/platform_device.h`
- Raw MMIO access:
  - `linux/io.h`
  Required by `exynos3_core_down_clock()` for direct writes to `PWR_CTRL1` and `PWR_CTRL2`.
- External parent clock names such as `xxti`, `xusbxti`, `audiocdclk`, and `m_bitclkhsdiv4_2l`, which must resolve in the larger SoC clock environment.

## Integration Points
- Early device-tree providers:
  - `samsung,exynos3250-cmu`
  - `samsung,exynos3250-cmu-dmc`
- Platform-driver provider:
  - `samsung,exynos3250-cmu-isp`
- The main CMU exports the majority of SoC clocks consumed by bus, storage, audio, UART, SPI, display, camera, GPU, and CPU-related drivers.
- The DMC CMU integrates with memory/DRAM-related consumers via `BPLL`, `EPLL`, `mout_dphy`, and the `div_dmc*` family.
- The CPU clock integration point is explicit in `exynos3250_cpu_clks[]`, which ties `armclk` to `CLK_MOUT_APLL` and `CLK_MOUT_MPLL_USER_C` and associates divider layouts with target frequencies.
- The ISP CMU integrates with camera/ISP-local consumers through gates such as `CLK_ISP`, `CLK_DRC`, `CLK_FD`, `CLK_LITE*`, `CLK_SPI*_ISP`, and `CLK_SCLK_MPWM_ISP`.

## Risks
- The file relies on manual table ordering, repeatedly noting that entries are sorted by register address and shift. Editing without preserving that convention can cause merge pain and make hardware cross-checking harder.
- `fin_pll` is explicitly hardcoded to `xusbxti` with a `HACK` comment until detection is implemented. That is a correctness risk if board reality differs from the assumption.
- `exynos3_core_down_clock()` performs direct register programming after CMU registration. If the provider context is wrong or register layout assumptions change, the CPU idle clock-down configuration could become unsafe.
- CPU frequency behavior depends on `e3250_armclk_d[]` matching hardware expectations. A bad divider entry could destabilize CPU rate transitions.
- The ISP gate section appears to label the `GATE_IP_ISP1` group but still references `GATE_IP_ISP0` in those entries. That may be intentional due to hardware layout, but it is a review hotspot because it looks like a copy/paste hazard.
- As with most static CMU descriptions, wrong parent ordering or divider widths will usually compile cleanly but manifest as bad rates or nonfunctional peripherals at runtime.

## Test/Build Signals
- Build signal:
  - The file should compile only if the Exynos3250 binding IDs, Samsung clock helper macros, and CPU/PLL helper types remain consistent.
- Early boot signal:
  - Main CMU and DMC CMU should register through `CLK_OF_DECLARE`.
  - A failure there would likely break downstream clock lookup during boot.
- Probe signal:
  - The ISP provider should bind through `platform_driver_probe()` during `subsys_initcall()`.
- Runtime signal:
  - Successful clock acquisition and sane rates for UART, SPI, MMC, display, ISP, and CPU consumers are indirect evidence that the mux/divider/gate tables are correct.
  - CPU idle behavior also depends on the post-registration writes in `exynos3_core_down_clock()`.
- Maintenance signal:
  - The extensive PLL tables and gate lists make this file sensitive to accidental drift from the dt-binding header and SoC manual; any change should be validated against both the binding IDs and the intended register map.
