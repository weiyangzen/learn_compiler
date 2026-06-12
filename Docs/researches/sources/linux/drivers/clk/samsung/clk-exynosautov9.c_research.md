# Research: sources/linux/drivers/clk/samsung/clk-exynosautov9.c

## Purpose

This file implements Samsung Common Clock Framework support for the ExynosAuto V9 SoC. It models the SoC's top-level clock controller and several leaf CMU domains, then registers those domains so Linux drivers can consume stable clock IDs from `dt-bindings/clock/samsung,exynosautov9.h`.

The domain coverage is broader than the Exynos990 file in this work item. It includes `CMU_TOP`, `CMU_BUSMC`, `CMU_CORE`, `CMU_DPUM`, `CMU_FSYS0`, `CMU_FSYS1`, `CMU_FSYS2`, `CMU_PERIC0`, `CMU_PERIC1`, and `CMU_PERIS`. The top CMU distributes shared PLL-derived clocks across compute, display, storage, and peripheral domains, while the leaf CMUs expose local bus, protocol, and gate clocks to block drivers.

## Important APIs/Data Structures

The central descriptor is again `struct samsung_cmu_info`. Each CMU block contributes one static instance, for example `top_cmu_info`, `busmc_cmu_info`, `core_cmu_info`, `dpum_cmu_info`, `fsys0_cmu_info`, `fsys1_cmu_info`, `fsys2_cmu_info`, `peric0_cmu_info`, `peric1_cmu_info`, and `peris_cmu_info`.

The file uses the Samsung clock descriptor tables from `clk.h` and `clk-pll.h`:

- `PLL(...)` creates `struct samsung_pll_clock` entries for the shared top PLLs and the `FSYS1` MMC PLL.
- `MUX(...)` creates parent-selection nodes at both top level and within leaf domains.
- `DIV(...)` creates rate divisors for shared top outputs and local serial/storage clocks.
- `struct samsung_fixed_factor_clock` captures fixed-ratio outputs in `top_fixed_factor_clks`.
- `GATE(...)` exposes leaf clocks actually consumed by devices such as PCIe, USB, UFS, MMC, watchdog, display, and serial peripherals.

The `clk_name` field in many non-top `samsung_cmu_info` instances is significant. It names the imported parent root for the local CMU, such as `dout_clkcmu_busmc_bus`, `dout_clkcmu_core_bus`, `dout_clkcmu_fsys1_bus`, or `dout_clkcmu_peric0_bus`. That expresses how leaf domains depend on top-generated outputs.

Registration uses `exynos_arm64_register_cmu()` from `clk-exynos-arm64.h`. `CLK_OF_DECLARE` is used only for the top CMU, while all other domains are matched through a `platform_driver`.

## Control Flow

The control flow is mostly declarative. Each CMU block is defined by register offsets, optional parent arrays, and one or more arrays of PLL, mux, divider, fixed-factor, and gate descriptors. The framework later walks those arrays to instantiate Linux clocks.

`CMU_TOP` is registered early through `exynosautov9_cmu_top_init()` and `CLK_OF_DECLARE`. That early path matters because the comment states that the top CMU is a dependency for other early domains.

All remaining domains are registered through `exynosautov9_cmu_probe()`. Probe is intentionally thin: it resolves the matching `struct samsung_cmu_info` from the device tree compatible via `of_device_get_match_data(dev)`, then passes that descriptor to `exynos_arm64_register_cmu(dev, dev->of_node, info)`.

The domain-specific clock trees vary by block:

- `BUSMC`, `CORE`, and `DPUM` are relatively small local trees built from one imported bus source, then divided and gated into a narrow set of outputs.
- `FSYS0` mainly gates many PCIe-related clocks.
- `FSYS1` is the most structurally rich leaf domain because it contains its own MMC PLL plus mux/divider chains for MMC and USB clocks.
- `FSYS2` gates UFS embedded and Ethernet-related outputs.
- `PERIC0` and `PERIC1` build repeated mux/divider/gate pipelines for USI serial interfaces and peripheral bus clocks.
- `PERIS` is a compact always-on style domain for watchdog and system register clocks.

## Dependencies

Linux framework dependencies are:

- `linux/clk-provider.h`
- `linux/mod_devicetable.h`
- `linux/of.h`
- `linux/platform_device.h`

Samsung- and SoC-specific dependencies are:

- `dt-bindings/clock/samsung,exynosautov9.h`
- `clk.h`
- `clk-exynos-arm64.h`

`clk-pll.h` is required here because the file instantiates top shared PLLs and the `FSYS1` MMC PLL, with PLL types including `pll_0822x` and `pll_0831x`.

Integration also depends on device tree nodes using the compatible strings listed in `exynosautov9_cmu_of_match`, including `samsung,exynosautov9-cmu-busmc`, `-core`, `-dpum`, `-fsys0`, `-fsys1`, `-fsys2`, `-peric0`, `-peric1`, and `-peris`, plus the early-declared `samsung,exynosautov9-cmu-top`.

## Integration Points

The file is a provider-side bridge between ExynosAuto V9 hardware clock registers and the Linux Common Clock Framework. Every registered clock becomes visible to device tree consumers that reference the exported IDs.

`CMU_TOP` is the main integration hub. It exports shared bus and functional clocks that become the root inputs for downstream CMUs. That is visible in the `clk_name` fields of the leaf `samsung_cmu_info` instances and in the user-mux definitions that select from top-domain outputs.

Functional block integration is concrete:

- `BUSMC` exposes DMA-related clocks.
- `CORE` provides central interconnect and CMU core clocks.
- `DPUM` covers display/decon/DPP/system MMU clocks.
- `FSYS0` and `FSYS1` cover PCIe, MMC, and USB paths.
- `FSYS2` covers UFS embedded storage and Ethernet.
- `PERIC0` and `PERIC1` expose serial peripheral clocks.
- `PERIS` exposes watchdog and system register clocks.

The driver’s `platform_driver` structure sets `.suppress_bind_attrs = true`, so binding is managed as a firmware-described clock-provider path rather than a user-driven hotplug interface.

## Risks

This file is also strongly table-driven, so its main failure modes are data-definition mistakes. Incorrect register offsets, parent lists, divider widths, or gate bits can pass compilation while producing invalid hardware behavior at boot or when leaf drivers request clocks.

The top CMU is a high-impact risk area because every downstream domain relies on it, either directly through gate outputs or indirectly through `clk_name` parent roots. A broken top clock definition can therefore destabilize many unrelated subsystems.

There are several signs that maintenance errors are easy here. The source contains repeated or overlapping register definitions in the top-domain macro block, including duplicated symbolic names and closely packed offsets. Even if those map to intended hardware layout, they increase review burden and the chance of accidental copy/paste mistakes in future edits.

Leaf domains with large repeated structures, especially `PERIC0` and `PERIC1`, are vulnerable to instance-number mismatches. `FSYS1` carries extra risk because it mixes a local PLL with muxes, dividers, and several storage/USB gate outputs; any parent or divider error there can affect performance-sensitive I/O.

As with other Samsung CMU drivers, the `CLKS_NR_*` constants must stay synchronized with the highest binding ID plus one. A stale value can truncate valid clock IDs or create indexing mismatches.

## Test/Build Signals

The immediate build signal is kernel compilation: the file must compile with the ExynosAuto V9 clock binding header and the Samsung clock framework headers, and it must link its `platform_driver` and `CLK_OF_DECLARE` paths correctly.

Boot-time signals are more meaningful than static tests because the file contains no self-test logic. Expected positive signals include:

- early registration of `CMU_TOP`;
- successful probe of each CMU node matched by `exynosautov9_cmu_of_match`;
- successful clock lookup by client drivers for DMA, display, PCIe, USB, UFS, MMC, watchdog, and serial peripherals;
- stable operation of domains whose local `clk_name` roots come from top-level `dout_clkcmu_*` outputs.

`FSYS1` deserves focused runtime validation because it is the only non-top domain in this file with its own PLL declaration. Storage and USB bring-up therefore provide strong integration signals for correct mux, divider, and gate registration.

The file itself does not emit custom diagnostics or perform defensive validation. In practice, build confidence comes from kernel compile coverage plus boot/runtime exercise of the dependent hardware blocks.
