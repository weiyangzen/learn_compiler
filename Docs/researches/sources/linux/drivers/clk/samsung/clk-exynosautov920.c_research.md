# Research: sources/linux/drivers/clk/samsung/clk-exynosautov920.c

## Purpose
This file implements the Samsung Common Clock Framework (CCF) driver for the ExynosAuto v920 SoC clock controller topology. It describes register maps, PLL rate tables, mux/divider/fixed-factor clock trees, and registration metadata for multiple CMU domains, then exposes those domains to the kernel through early device-tree clock registration for foundational domains and a platform driver for the remaining power-domain-backed blocks.

## Important APIs/Data Structures
- `struct samsung_cmu_info`: Central descriptor for each CMU domain. Each instance points at the domain's PLL, mux, divider, and fixed-factor clock arrays, the set of tracked register offsets, the number of exported clock IDs, and in many non-root domains a `clk_name` parent anchor used to connect this CMU to an upstream clock.
- `struct samsung_pll_clock`, `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_fixed_factor_clock`: Static tables built with Samsung clock macros such as `PLL(...)`, `MUX(...)`, `DIV(...)`, and `FFACTOR(...)`. These define the actual clock graph visible to CCF.
- `struct samsung_pll_rate_table`: Used for CPU, shared, HSI2, and G3D PLL programming points. The file hardcodes supported PLL outputs rather than calculating them dynamically.
- `exynos_arm64_register_cmu(...)`: Registration helper used both in early init callbacks and in the runtime probe path. This is the key integration API that converts a `samsung_cmu_info` description into live clock providers and register accessors.
- `CLK_OF_DECLARE(...)`: Used for `cmu-top`, `cmu-cpucl0`, `cmu-cpucl1`, and `cmu-cpucl2` so those domains come up before general platform-driver probing.
- `of_device_get_match_data(...)`: Used by the shared platform probe to choose the correct `samsung_cmu_info` for late-registered domains.
- `struct of_device_id exynosautov920_cmu_of_match[]`: Binds device-tree compatible strings for `peric0`, `peric1`, `misc`, `hsi0`, `hsi1`, `hsi2`, `m2m`, `mfc`, `mfd`, and `g3d` to their descriptors.

## Control Flow
- File initialization is split into two phases.
- Early phase:
  `exynosautov920_cmu_top_init()`, `exynosautov920_cmu_cpucl0_init()`, `exynosautov920_cmu_cpucl1_init()`, and `exynosautov920_cmu_cpucl2_init()` are registered with `CLK_OF_DECLARE`. Each calls `exynos_arm64_register_cmu(NULL, np, &..._cmu_info)`.
- This ordering matters because the comment above `cmu-top` states it must be registered early as a dependency for other early domains. The CPU cluster domains also expose dedicated `clk_name` roots (`cpucl0`, `cpucl1`, `cpucl2`) and depend on top-level clock production.
- Late phase:
  `exynosautov920_cmu_init()` registers `exynosautov920_cmu_driver` via `core_initcall`.
- When a matching platform device appears, `exynosautov920_cmu_probe()` retrieves the descriptor from `of_device_get_match_data(dev)` and passes it to `exynos_arm64_register_cmu(dev, dev->of_node, info)`.
- Within each domain, the effective clock tree is purely data-driven:
  PLL sources feed muxes, muxes feed dividers or fixed-factor clocks, and those outputs become parent clocks for downstream CMUs or consumer IP blocks. No imperative runtime sequencing exists beyond descriptor registration.

## Dependencies
- Linux clock/provider and platform infrastructure:
  `linux/clk-provider.h`, `linux/of.h`, `linux/platform_device.h`, `linux/mod_devicetable.h`.
- Samsung clock framework internals:
  local headers `clk.h` and `clk-exynos-arm64.h` provide the descriptor types, helper macros, and `exynos_arm64_register_cmu`.
- Device-tree ABI:
  `dt-bindings/clock/samsung,exynosautov920.h` supplies exported clock IDs used in the `CLKS_NR_*` bounds and named clock outputs.
- Device tree compatible strings are required for every CMU registration path.

## Integration Points
- Top-level CMU:
  `top_cmu_info` is the upstream source domain. It exports shared PLL outputs, top-level muxes/dividers, and fixed-factor derivatives like `dout_shared*` and `dout_tcxo_div2`.
- CPU cluster domains:
  `cpucl0_cmu_info`, `cpucl1_cmu_info`, and `cpucl2_cmu_info` are registered early and publish per-cluster clock roots. Their `.clk_name` values indicate they integrate as named subtrees rather than anonymous standalone providers.
- Peripheral and subsystem domains:
  `peric0`, `peric1`, `misc`, `hsi0`, `hsi1`, `hsi2`, `m2m`, `mfc`, `mfd`, and `g3d` are all reachable through the platform driver match table. Most set `.clk_name = "noc"`, which indicates they are intended to attach under a shared NoC-facing parent clock exported elsewhere.
- Consumer integration happens through DT clock provider registration, with each `nr_clk_ids` value defining how many binding IDs the domain exposes to other drivers.

## Risks
- The file is heavily table-driven, so silent integration bugs can come from mismatched register offsets, incorrect parent names, or stale `CLKS_NR_*` limits. The comments explicitly note those limits must equal the last clock ID plus one; an off-by-one here would corrupt exported clock ID handling.
- Several domains depend on string-based parent linkage such as `"noc"`, `"cpucl0"`, and named PLL/divider outputs. Renaming a clock in one table without updating consumers in another domain would break registration or leave clocks orphaned.
- Early and late registration are intentionally mixed. If DT compatibility, init ordering, or parent availability changes, the CPU/top domains could fail before the platform driver ever runs.
- The file contains many CMU-specific register lists. If a required register is omitted from a domain's `clk_regs[]`, suspend/resume or save/restore style framework behavior may become incomplete depending on how the Samsung helper uses that list.
- PLL programming points are fixed tables. New operating points require coordinated updates here and in firmware/DT expectations; otherwise requested rates may be unavailable.

## Test/Build Signals
- Build-time signals:
  successful compilation requires the ExynosAuto v920 dt-binding header and the Samsung clock helper headers/macros to stay in sync with all referenced clock IDs and macro invocations.
- Probe/init signals:
  successful boot should show early registration of `samsung,exynosautov920-cmu-top` and the three CPU cluster CMUs before late platform-driver registration of the other compatible domains.
- Runtime functional signals:
  downstream drivers that consume clocks from PERIC, HSI, MFC, MFD, M2M, or G3D should be able to acquire named clocks without `-ENOENT`, which indirectly validates the `nr_clk_ids`, parent naming, and DT compatible wiring.
- Regression indicators visible from source:
  any change to the dt-binding clock ID tail values, the compatible strings in `exynosautov920_cmu_of_match[]`, or the `clk_name` anchors is high risk and should trigger focused boot/probe verification even though this file contains no self-tests.
