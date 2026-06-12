# Research: sources/linux/drivers/clk/samsung/clk-exynos7870.c

## Purpose

This file provides Common Clock Framework support for the Exynos7870 SoC. It describes several CMU domains in one place: `MIF`, `DISPAUD`, `FSYS`, `G3D`, `ISP`, `MFCMSCL`, and `PERI`. The `MIF` domain acts as a top-level distributor for many downstream domain clocks, while the other domains either derive local clocks from their own PLLs or consume bus and functional clocks exported from `MIF`.

## Important APIs And Data Structures

- `struct samsung_cmu_info`: One instance per CMU domain, used as the generic contract with the Samsung clock framework.
- Clock topology tables:
  - `struct samsung_pll_clock`
  - `struct samsung_mux_clock`
  - `struct samsung_div_clock`
  - `struct samsung_gate_clock`
  - `struct samsung_fixed_factor_clock`
  - `struct samsung_fixed_rate_clock`
- Declarative macros from `clk.h`: `PLL`, `MUX`, `DIV`, `GATE`, `FFACTOR`, `FRATE`, and `PNAME`.
- `exynos_arm64_register_cmu(dev, dev->of_node, info)`: The arm64-oriented registration helper used at probe time.
- `of_device_get_match_data(dev)`: Selects the correct `samsung_cmu_info` for the matched compatible.
- `platform_driver_register` plus `core_initcall`: The registration path for the later-probed CMU driver.
- DT clock IDs from `<dt-bindings/clock/samsung,exynos7870-cmu.h>`.

## Control Flow

The file mixes declarative clock descriptions with one shared probe path:

1. Each CMU section declares register offsets, parent name arrays, clock tables, and one `samsung_cmu_info`.
2. The platform driver's `of_match_table` maps compatible strings to the correct `samsung_cmu_info`.
3. `exynos7870_cmu_probe()` fetches that pointer with `of_device_get_match_data()` and passes it to `exynos_arm64_register_cmu()`.
4. `exynos7870_cmu_init()` registers the platform driver through `core_initcall`, allowing normal device-model probing.

The file-level clock graph is centered on `MIF`:

- `MIF` owns three PLLs (`mem`, `media`, `bus`), fixed-factor halves, a large set of muxes/dividers, and many exported `gout_mif_cmu_*` clocks. Those outputs feed other domains such as `ISP`, `DISPAUD`, `FSYS`, `MFCMSCL`, and `PERI`.
- `DISPAUD` adds local display/audio PLLs and combines them with user-selectable paths and fixed-rate external-like byte clocks.
- `FSYS` is simpler: one USB PLL, one fixed-rate PHY clock, and gates for MMC, SROMC, PDMA, USB20DRD, and related bus clocks.
- `G3D` and `ISP` each build a local PLL-centered clock tree, then mix in upstream MIF-distributed clocks using user muxes.
- `MFCMSCL` is a smaller domain that mainly muxes MIF-sourced clocks and gates MSCL/MFC subblocks.
- `PERI` is gate-heavy and mostly distributes already-derived bus and serial clocks to GPIO, I2C/HSI2C, UART, SPI, watchdog, TMU, and similar peripherals.

This structure means the main runtime behavior is not algorithmic but graph assembly: each domain registers a named clock tree, and consumers later call into the CCF to enable, reparent, or change rates.

## Dependencies

- Linux clock and platform infrastructure through:
  - `<linux/clk-provider.h>`
  - `<linux/mod_devicetable.h>`
  - `<linux/of.h>`
  - `<linux/platform_device.h>`
- Samsung-specific helpers in `clk.h` and `clk-exynos-arm64.h`.
- DT ABI in `<dt-bindings/clock/samsung,exynos7870-cmu.h>`.
- PLL implementations such as `pll_1417x`.
- Parent clocks supplied either by the oscillator (`oscclk`) or by other CMU domains in the same file using exported names like `gout_mif_cmu_isp_cam`, `gout_mif_cmu_peri_uart0`, or `gout_mif_cmu_fsys_usb20drd_refclk`.

The strongest dependency inside the file is on the `MIF` domain naming scheme because several other domains use MIF-generated gate outputs as parents.

## Integration Points

- Device tree compatible bindings in the driver's match table:
  - `samsung,exynos7870-cmu-mif`
  - `samsung,exynos7870-cmu-dispaud`
  - `samsung,exynos7870-cmu-fsys`
  - `samsung,exynos7870-cmu-g3d`
  - `samsung,exynos7870-cmu-isp`
  - `samsung,exynos7870-cmu-mfcmscl`
  - `samsung,exynos7870-cmu-peri`
- `exynos_arm64_register_cmu()` is the core integration hook into the Samsung arm64 clock infrastructure.
- The various exported gate names are integration points for Linux drivers covering display, audio, MMC, USB, GPU, ISP/camera, multimedia codecs, UART/SPI/I2C, and watchdog/timer blocks.
- `clk_regs` arrays serve suspend/resume or state-tracking needs in the common Samsung CMU code.

## Risks

- The `MIF` domain is a fan-out hub. A parent-name or gate-definition bug there can cascade into several apparently unrelated domains failing to probe or function.
- Several domains use paired gate and mux register aliases with the same numeric offset but different semantic names. That matches hardware layout, but it increases maintenance risk because the distinction is conceptual rather than address-based.
- Many gates are flagged `CLK_IS_CRITICAL` or `CLK_SET_RATE_PARENT`; incorrect use can either keep too much hardware permanently enabled or allow a rate change to propagate farther upstream than expected.
- The file relies heavily on name-based integration across domains. Missing or renamed providers would typically fail only at runtime.
- Fixed-rate clocks such as USB PHY or ISP sensor byte clocks encode board/SoC assumptions directly in the clock tree. If those assumptions differ on a variant, consumers may receive incorrect rates.
- The platform driver's probe path has no visible local error handling beyond delegating registration to `exynos_arm64_register_cmu()`, so diagnosis depends on the generic framework logging useful failures.

## Test/Build Signals

- Build signals:
  - Compilation checks the presence of all referenced clock IDs, macro families, helper prototypes, and compatible table wiring.
  - The translation unit is large but declarative; most breakage will appear as missing symbols, malformed macro invocations, or enum/header drift.
- Runtime signals:
  - Platform probing of all matched CMU DT nodes is the first signal that the file integrates correctly.
  - Serial, MMC, USB20DRD, GPU, ISP/camera, display/audio, and multimedia codec functionality are practical downstream validation points because each maps directly to one or more gate trees defined here.
  - Clock framework inspection tools such as `clk_summary` should show resolved parentage from `MIF` into child domains.
  - Suspend/resume is relevant because each domain enumerates registers that the common CMU code is expected to preserve.
- There are no dedicated tests in this file; validation is integration-based through successful boot, probe logs, and peripheral operation.
