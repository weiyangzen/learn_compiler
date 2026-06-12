# Research: sources/linux/drivers/clk/samsung/clk-exynos850.c

## Purpose
This file describes the Exynos850 common clock framework topology for multiple clock management units (CMUs): TOP, APM, AUD, CMGP, CPUCL0, CPUCL1, G3D, HSI, IS, MFCMSCL, PERI, CORE, and DPU. Its job is to expose the SoC clock tree to the Samsung clock framework and the Linux common clock framework by enumerating PLLs, muxes, dividers, gates, fixed clocks, and CPU clock transition data for each domain.

## Important APIs and Data Structures
`struct samsung_cmu_info` is the central descriptor for each CMU domain. Each instance collects pointers to domain-local `samsung_pll_clock`, `samsung_mux_clock`, `samsung_div_clock`, `samsung_gate_clock`, `samsung_fixed_rate_clock`, and `samsung_cpu_clock` arrays, along with clock ID counts and register lists.

`CLK_OF_DECLARE(...)` is used for early registration of `CMU_TOP`, `CMU_CPUCL0`, `CMU_CPUCL1`, and `CMU_PERI`, via `exynos850_cmu_top_init`, `exynos850_cmu_cpucl0_init`, `exynos850_cmu_cpucl1_init`, and `exynos850_cmu_peri_init`. These domains are brought up before the generic platform driver because other early domains depend on their outputs.

`exynos_arm64_register_cmu(dev, np, info)` is the operative registration API. The file never programs hardware directly in imperative code; instead it feeds `exynos_arm64_register_cmu` with declarative tables.

`CPU_CLK(...)` plus `struct exynos_cpuclk_cfg_data exynos850_cluster_clk_d[]` model CPU cluster clock switching. `cpucl0_cmu_info` and `cpucl1_cmu_info` set `.manual_plls = true`, indicating those cluster PLLs are expected to be handled in a manual mode compatible with rate switching.

The `PNAME(...)` parent-name arrays are also structural: they encode allowed parent relationships for mux clocks and therefore define much of the actual clock tree behavior.

## Control Flow
Most of the file is static data construction. For each CMU block, the code follows a repeated pattern:

1. Define register offsets and a `*_clk_regs[]` save/restore list.
2. Define parent-name arrays with `PNAME(...)`.
3. Declare PLL, mux, divider, gate, fixed-rate, or CPU clock tables as needed.
4. Pack those tables into a `struct samsung_cmu_info`.

Initialization then splits in two paths:

Early path: `CLK_OF_DECLARE` hooks call `exynos_arm64_register_cmu(NULL, np, &..._cmu_info)` during device-tree clock initialization for TOP, CPUCL0, CPUCL1, and PERI. The comments explain the dependency reasons: TOP feeds other early domains, CPU cluster clocks must exist early, and PERI is also registered early here.

Platform path: `core_initcall(exynos850_cmu_init)` registers `exynos850_cmu_driver`. `exynos850_cmu_probe` looks up a `samsung_cmu_info` pointer from `of_device_get_match_data(dev)` and passes it to `exynos_arm64_register_cmu(dev, dev->of_node, info)`. This covers APM, AUD, CMGP, G3D, HSI, IS, MFCMSCL, CORE, and DPU.

There is no custom error handling or post-registration sequencing in this file; success depends on the integrity of the static clock descriptions and the generic helper behavior.

## Dependencies
Kernel-facing dependencies are `linux/clk-provider.h`, `linux/of.h`, `linux/platform_device.h`, and `linux/mod_devicetable.h`.

Samsung-specific dependencies are `"clk.h"`, `"clk-cpu.h"`, and `"clk-exynos-arm64.h"`, which provide the table macros, CPU clock support, and the `exynos_arm64_register_cmu` helper used everywhere in the file.

Device-tree clock IDs come from `<dt-bindings/clock/exynos850.h>`. The `CLKS_NR_*` macros are defined as the last exported clock ID plus one, so they must stay synchronized with that binding header.

The declarative tables also depend on external parent clock names such as `oscclk`, `rtcclk`, `ioclk_audiocdclk*`, and cross-domain outputs like `dout_clkcmu_apm_bus`; those names must match providers registered elsewhere in the clock tree.

## Integration Points
The main integration point is the device tree. The file binds early domains through `CLK_OF_DECLARE` compatibles such as `samsung,exynos850-cmu-top` and later domains through `exynos850_cmu_of_match`.

Cross-domain integration is explicit in parent lists and `.clk_name` fields. Examples include `apm_cmu_info.clk_name = "dout_clkcmu_apm_bus"`, CPU cluster domains using `dout_cpucl0_switch` and `dout_cpucl1_switch`, and many mux parents referencing outputs produced by TOP. This means registration order matters: TOP must exist before consumers can resolve those parent names.

CPU clock integration is more specialized than the rest of the file. `cpucl0_cpu_clks[]` and `cpucl1_cpu_clks[]` tie this driver into Samsung’s CPU clock switching logic rather than only generic gate/divider plumbing.

The platform driver side integrates only the non-early CMUs, so future domain additions need a deliberate choice between early `CLK_OF_DECLARE` registration and the later `platform_driver` path.

## Risks
The file is table-heavy and therefore vulnerable to silent mismatches: wrong register offsets, bit positions, parent ordering, or `CLKS_NR_*` values will compile cleanly but mis-register clocks or switch them incorrectly at runtime.

The comment above `top_pll_clks[]` notes that the TOP core PLLs intentionally omit rate tables because `MANUAL_PLL_CTRL` is not enabled by default. That is a subtle behavioral constraint; adding rate tables there without changing hardware control assumptions would make `set_rate` fail.

CPU domains are especially sensitive. Incorrect `cpu_pll_rates[]`, `exynos850_cluster_clk_d[]`, or `CPU_CLK(...)` layout data can break frequency transitions or safe parent switching for active cores.

Cross-domain name coupling is another risk. Many domains consume strings exported by TOP or other blocks, so typos or renamed clocks can fail late during registration or produce incomplete trees that are hard to diagnose from this file alone.

Because the driver mostly delegates to generic helpers, debugging often requires understanding both this file’s static declarations and the registration semantics in the Samsung clock framework. The local code gives little runtime instrumentation.

## Test and Build Signals
Build signals are primarily compile-time: this file must align with the macros and struct definitions from Samsung clock headers and with the clock IDs from `dt-bindings/clock/exynos850.h`. Any missing macro or struct drift will fail the build.

Runtime signals come from successful clock-provider registration during boot. Early domains should register through `CLK_OF_DECLARE`, while the remaining domains should probe via `exynos850_cmu_driver` at `core_initcall` time.

Functional validation would focus on whether consumers can acquire the exported clock IDs, whether parent switching works for cross-domain clocks, and whether CPU cluster rates can transition safely using the `cpucl0` and `cpucl1` descriptors.

The file contains no direct self-tests, assertions, or diagnostics beyond what the common clock framework and Samsung helpers may emit. Practical regression signals would therefore come from boot logs, clock tree inspection, and subsystem bring-up for audio, storage, GPU, ISP, and CPU frequency control.
