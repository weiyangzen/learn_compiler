# Research: sources/linux/drivers/clk/samsung/clk-exynos990.c

## Purpose

This file implements Common Clock Framework support for the Exynos990 SoC's Samsung CMU blocks. It describes the clock trees for the early top-level clock controller and several leaf domains, then registers those domains so device tree consumers can resolve clock IDs from `dt-bindings/clock/samsung,exynos990.h`.

The file is split into domain-local descriptions for `CMU_TOP`, `CMU_HSI0`, `CMU_PERIC0`, `CMU_PERIC1`, and `CMU_PERIS`. `CMU_TOP` is the fan-out source for PLLs, muxes, dividers, and gates that feed the rest of the SoC, while the other domains mostly expose local mux/divider/gate slices for I/O and peripheral fabrics.

## Important APIs/Data Structures

The main integration structure is `struct samsung_cmu_info`. Each domain defines one static instance such as `top_cmu_info`, `hsi0_cmu_info`, `peric0_cmu_info`, `peric1_cmu_info`, or `peris_cmu_info`, and populates the relevant arrays for `.pll_clks`, `.mux_clks`, `.div_clks`, `.fixed_factor_clks`, `.gate_clks`, `.nr_clk_ids`, and `.clk_regs`.

Clock topology is declared through the Samsung clock descriptor types and macros from `clk.h` and `clk-pll.h`:

- `struct samsung_pll_clock` via `PLL(...)` for source PLLs like `fout_shared*_pll`, `fout_mmc_pll`, and `fout_g3d_pll`.
- `struct samsung_mux_clock` via `MUX(...)` for parent selection nodes such as `mout_pll_*`, `mout_cmu_*`, and local user muxes in peripheral domains.
- `struct samsung_div_clock` via `DIV(...)` for post-mux rate shaping such as `dout_cmu_*` and local USI/UART divider outputs.
- `struct samsung_fixed_factor_clock` for top-level derived outputs in `cmu_top_ffactor`.
- `struct samsung_gate_clock` via `GATE(...)` for exported leaf clocks consumed by other drivers.

The file uses `CLK_OF_DECLARE` for early registration of `CMU_TOP` and `CMU_PERIS`, and a normal `platform_driver` plus `of_device_id` match table for later-probed domains. The key registration API is `exynos_arm64_register_cmu()`.

Important data also includes the large register-offset arrays such as `top_clk_regs`, `hsi0_clk_regs`, `peric0_clk_regs`, `peric1_clk_regs`, and `peris_clk_regs`. Those arrays enumerate every register that the Samsung clock framework may save, restore, or touch while instantiating the domain.

## Control Flow

The file follows a declarative-then-registration pattern.

First, each domain declares register offsets, parent-name arrays, and clock descriptor arrays. In `CMU_TOP`, the sequence is broad: PLL definitions feed muxes, muxes feed dividers and fixed-factor clocks, and those feed gate clocks. In `HSI0`, `PERIC0`, `PERIC1`, and `PERIS`, the path is narrower and mostly starts from a domain bus clock imported from top-level `CLKCMU_*` outputs.

Early boot flow is explicit for two domains. `exynos990_cmu_top_init()` registers `top_cmu_info` through `CLK_OF_DECLARE`, and `exynos990_cmu_peris_init()` does the same for `peris_cmu_info` because the comment notes `CMU_PERIS` is needed by the MCT early in boot.

The remaining domains are bound through `exynos990_cmu_probe()`. Probe obtains the `struct samsung_cmu_info *` from `of_device_get_match_data(dev)`, then calls `exynos_arm64_register_cmu(dev, dev->of_node, info)` and returns success without additional per-domain branching. The selected domain depends entirely on the device tree compatible string in `exynos990_cmu_of_match`.

## Dependencies

Direct header dependencies are Linux clock/provider and platform infrastructure headers:

- `linux/clk-provider.h`
- `linux/mod_devicetable.h`
- `linux/of.h`
- `linux/platform_device.h`

Samsung-specific dependencies are:

- `dt-bindings/clock/samsung,exynos990.h` for exported clock IDs and `CLKS_NR_*` bounds.
- `clk.h` for Samsung clock descriptor macros and `struct samsung_cmu_info`.
- `clk-exynos-arm64.h` for `exynos_arm64_register_cmu()`.
- `clk-pll.h` for PLL type support such as `pll_0717x`, `pll_0718x`, and `pll_0732x`.

The file also depends on the device tree having separate nodes for `samsung,exynos990-cmu-top`, `-cmu-peris`, `-cmu-hsi0`, `-cmu-peric0`, and `-cmu-peric1`.

## Integration Points

This driver integrates upward with the Linux Common Clock Framework by registering clock providers for Exynos990 CMU domains. Other drivers consume the exported IDs through device tree phandles and the Exynos990 clock binding header.

`CMU_TOP` is the primary upstream integration point for the rest of the SoC. It exports shared PLLs, bus clocks, and functional domain clocks for display, memory, camera, PCIe, UFS, USB, NPU, MFC, and peripheral buses. Later CMU blocks rely on top-domain outputs as their parent clocks.

`CMU_PERIS` is treated specially because the timer path depends on it during early boot. `CMU_HSI0` exposes high-speed I/O clocks, while `CMU_PERIC0` and `CMU_PERIC1` expose many USI/UART/I2C-related mux/divider/gate combinations for low-speed peripherals.

At runtime the `platform_driver` only handles `hsi0`, `peric0`, and `peric1`. `top` and `peris` are intentionally outside that late probe path because they are already registered through `CLK_OF_DECLARE`.

## Risks

The file is heavily table-driven, so most risk comes from declarative mismatches rather than procedural bugs. A wrong register offset, parent-name array, bit position, or clock ID can silently register a clock tree that compiles cleanly but drives incorrect hardware state.

The top domain is especially sensitive because it fans out clocks for many functional blocks. Errors there can cascade into multiple downstream CMUs. The requirement comments that `CLKS_NR_*` must stay equal to the last clock ID plus one are another maintenance hazard; stale bounds can break provider indexing or leave valid IDs unreachable.

The early-registration split is another integration risk. If the device tree or Kconfig setup assumes `CMU_TOP` or `CMU_PERIS` are only available after the platform driver probes, early consumers such as the MCT can fail. Conversely, duplicating those nodes in a way that causes double registration would also be problematic.

Peripheral sections include dense sets of similar USI/UART clocks. Those are easy to miswire because many names differ only by instance number. Reviewers need to check parent selection, divider width, and gate register/bit mapping carefully.

## Test/Build Signals

Build success for this file is primarily a compile/link signal inside the Linux kernel clock subsystem. Useful indicators are that the file compiles against the Exynos990 clock binding header, resolves Samsung clock macros, and links the `platform_driver` and `CLK_OF_DECLARE` registration paths.

Runtime validation signals are device-tree based rather than unit-test based. Good signs include successful registration of the top and peris providers during early boot, successful probe of the matched `hsi0`/`peric0`/`peric1` CMU nodes, and correct clock lookup by downstream peripheral drivers.

The comments provide two concrete sanity signals:

- `CMU_TOP` must register early because other early domains depend on it.
- `CMU_PERIS` must register early because it is a dependency for the MCT.

There are no self-tests in the file, no explicit error handling beyond framework registration, and no custom debug output. Practical verification therefore comes from kernel build coverage, boot logs, and successful operation of timer, HSI, and peripheral devices that depend on these clocks.
