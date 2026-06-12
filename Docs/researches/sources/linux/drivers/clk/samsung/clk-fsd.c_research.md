# Research: sources/linux/drivers/clk/samsung/clk-fsd.c

## Purpose
This file implements the Samsung/Tesla FSD SoC clock-controller description for Linux CCF. It defines the CMU clock trees for the root CMU block and several subsystem domains (`peric`, `fsys0`, `fsys1`, `imem`, `mfc`, and `cam_csi`), then registers them through a combination of early `CLK_OF_DECLARE` hooks for foundational domains and a platform driver for domains associated with power-managed blocks.

## Important APIs/Data Structures
- `struct samsung_cmu_info`: The main per-domain descriptor. Each domain advertises its PLLs, muxes, dividers, gates, and sometimes fixed-rate clocks, plus its tracked register offsets, clock-ID count, and occasionally a `clk_name` string that names the upstream parent clock expected from another CMU.
- `struct samsung_pll_rate_table` and `struct samsung_pll_clock`: Used by the root CMU plus the `mfc` and `cam_csi` domains to define explicit PLL outputs.
- `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`, `struct samsung_fixed_rate_clock`: Static CCF topology tables assembled via Samsung macros such as `MUX`, `DIV`, `GATE`, and `FRATE`.
- `samsung_cmu_register_one(...)`: Used by the early `fsd_clk_cmu_init()` and `fsd_clk_imem_init()` paths. This differs from the runtime probe path and suggests those domains do not need the arm64 helper used for the power-domain-backed CMUs.
- `exynos_arm64_register_cmu(...)`: Used from `fsd_cmu_probe()` for the late-registered domains.
- `CLK_OF_DECLARE(...)`: Registers `tesla,fsd-clock-cmu` and `tesla,fsd-clock-imem` during early DT clock setup.
- `of_device_get_match_data(...)` plus `struct of_device_id fsd_cmu_of_match[]`: Select the correct `samsung_cmu_info` for `peric`, `fsys0`, `fsys1`, `mfc`, and `cam_csi`.

## Control Flow
- Root/early domain registration:
  `fsd_clk_cmu_init()` registers the CMU root block by calling `samsung_cmu_register_one(np, &cmu_cmu_info)`.
- `fsd_clk_imem_init()` registers the IMEM domain the same way, also through `CLK_OF_DECLARE`.
- These early registrations establish shared PLL outputs and internal memory clocks before generic platform-device probing.
- Runtime domain registration:
  `fsd_cmu_init()` installs the `fsd_cmu_driver` at `core_initcall` time.
- `fsd_cmu_probe()` runs per matching DT node, resolves the domain descriptor with `of_device_get_match_data(dev)`, and hands it to `exynos_arm64_register_cmu(dev, dev->of_node, info)`.
- The source explicitly documents these probe-managed CMUs as power-domain-related blocks that “need runtime PM to be implemented,” which explains why they are not all brought up with `CLK_OF_DECLARE`.
- Within each CMU, control flow remains declarative:
  PLL outputs feed muxes, muxes feed divider stages, divider outputs feed gates, and those gates or fixed clocks become exported clocks for downstream IP.

## Dependencies
- Core Linux headers:
  `linux/clk-provider.h`, `linux/init.h`, `linux/kernel.h`, `linux/of.h`, `linux/platform_device.h`, and `linux/mod_devicetable.h`.
- Samsung clock internals:
  local `clk.h` and `clk-exynos-arm64.h`.
- FSD device-tree binding:
  `dt-bindings/clock/fsd-clk.h` provides the exported numeric clock IDs and the tail constants used by `CLKS_NR_*`.
- DT compatible strings are central to both the early `CLK_OF_DECLARE` domains and the late platform-driver domains.

## Integration Points
- Root CMU domain:
  `cmu_cmu_info` publishes shared PLL outputs and common divisors such as `dout_cmu_pll_shared0_div4` and `dout_cmu_pll_shared1_div9`. Downstream domains reference these names as their integration anchors.
- Downstream domains:
  `peric_cmu_info`, `fsys0_cmu_info`, and `fsys1_cmu_info` each set `.clk_name` to a specific upstream divider output, showing that they are attached under clocks exported by the root CMU rather than under generic names.
- Early IMEM:
  `imem_cmu_info` is registered early, implying IMEM clocks are foundational enough to avoid deferred platform-driver setup.
- Media and camera:
  `mfc_cmu_info` and `cam_csi_cmu_info` include their own PLL descriptions, which means they are semi-self-contained domains but still rely on the Samsung CMU registration framework and DT matching.
- Consumer drivers integrate through the common clock provider interface using the IDs from `fsd-clk.h`.

## Risks
- `CLKS_NR_*` values must remain aligned with the last exported binding ID plus one. This file uses that convention repeatedly; stale values would cause missing or out-of-range clock registrations.
- Parent linkage is string-based and cross-domain. Examples include `.clk_name` values such as `"dout_cmu_pll_shared0_div4"`, `"dout_cmu_fsys0_shared1div4"`, and `"dout_cmu_fsys1_shared0div4"`. Any rename or topology change in the root CMU can break dependent domains silently.
- The root CMU and IMEM use `samsung_cmu_register_one`, while probe-managed domains use `exynos_arm64_register_cmu`. That split implies different lifecycle expectations; moving a domain between the two models without handling runtime PM and parent ordering could regress boot or resume behavior.
- Many gates are marked `CLK_IGNORE_UNUSED`, which reduces accidental shutdown of critical clocks but can also mask unused-clock cleanup problems and make power regressions harder to notice.
- The comment above `fsd_cmu_of_match[]` says these CMUs need runtime PM to be implemented. If runtime PM support is incomplete elsewhere, probe-managed domains may have latent enable/disable or resume sequencing issues not visible from this file alone.

## Test/Build Signals
- Build-time signals:
  the file should compile only when `dt-bindings/clock/fsd-clk.h` and the Samsung clock helper macros remain synchronized with every referenced clock ID and topology macro.
- Early boot signals:
  successful DT clock initialization should register `tesla,fsd-clock-cmu` and `tesla,fsd-clock-imem` before the platform driver handles later CMUs.
- Probe signals:
  `tesla,fsd-clock-peric`, `tesla,fsd-clock-fsys0`, `tesla,fsd-clock-fsys1`, `tesla,fsd-clock-mfc`, and `tesla,fsd-clock-cam_csi` should bind through `fsd_cmu_driver`; failures there would suggest compatible-string mismatches or parent-clock registration issues.
- Functional signals:
  peripheral drivers for UART/SPI/EQOS/UFS/PCIe/media/camera should be able to request their clocks successfully, which indirectly validates the mux/divider/gate tables and the upstream `.clk_name` connections.
- There are no in-file unit tests or build assertions beyond C compilation. The strongest source-level regression triggers are changes to DT compatible strings, parent clock names, gate IDs, or the final binding-ID constants used in `CLKS_NR_*`.
