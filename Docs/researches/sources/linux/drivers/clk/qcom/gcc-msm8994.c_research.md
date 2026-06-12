# Research: sources/linux/drivers/clk/qcom/gcc-msm8994.c

## Purpose

This file implements the Qualcomm GCC driver for MSM8994 and the related MSM8992 variant. It describes the top-level clocks managed by the GCC block, including alpha PLL roots, RCG-based rate generators, gate clocks for serial, storage, PCIe, USB, UFS, TSIF, and miscellaneous fabric paths, plus reset lines and a small set of GDSC power domains. The driver also contains compatibility logic that prunes unsupported clocks and swaps rate tables when the same source file is used on MSM8992.

## Important APIs and Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` model the main PLL roots: `gpll0_early`/`gpll0` and `gpll4_early`/`gpll4`. The “early” objects expose the raw alpha PLLs; the paired post-divider clocks export the postdivided outputs used by the rest of the tree.
- Parent selection is encoded through `gcc_xo_gpll0_map`, `gcc_xo_gpll0_gpll4_map`, and the corresponding `clk_parent_data` arrays. These tables are reused across many RCGs.
- `struct freq_tbl` plus `struct clk_rcg2` definitions describe source clocks for UFS, USB3, BLSP I2C/SPI/UART, GP clocks, PCIe aux/pipe, PDM, SDCC, TSIF, and PHY helper clocks. The rate tables include SoC-specific alternates such as `ftbl_sdcc1_apps_clk_src_8992` and `ftbl_blsp1_qup_spi_apps_clk_src_8992`.
- `struct clk_branch` objects turn those sources into consumer-facing gates and bus clocks like `gcc_pcie_0_*`, `gcc_ufs_*`, `gcc_usb30_*`, and BLSP/UART/QUP clocks.
- `struct gdsc` instances (`pcie_0_gdsc`, `pcie_1_gdsc`, `usb30_gdsc`, `ufs_gdsc`) attach coarse-grained power domains to the same controller.
- `static struct clk_regmap *gcc_msm8994_clocks[]` is the key exported array. It intentionally contains some `NULL` entries for legacy ABI reasons, explicitly documenting clocks that should no longer be managed here even though binding IDs remain reserved.
- `static const struct qcom_reset_map gcc_msm8994_resets[]`, `static const struct regmap_config gcc_msm8994_regmap_config`, and `static const struct qcom_cc_desc gcc_msm8994_desc` package the clock, reset, and GDSC metadata for generic registration.
- `qcom_cc_probe()` from `common.h` is the single registration helper used by probe after any MSM8992-specific descriptor adjustments.

## Control Flow

The file is largely static data followed by a short compatibility-sensitive probe path.

1. PLL roots are defined first, then shared parent maps and per-clock frequency tables.
2. Numerous `clk_rcg2` source clocks are declared for storage, interconnect, peripherals, and PHY-related paths.
3. Matching `clk_branch` gates expose these sources to consumers and model simple on/off bus clocks.
4. GDSC, reset, and top-level descriptor arrays are assembled near the end of the file.
5. `gcc_msm8994_probe()` performs the dynamic behavior:
   - For `"qcom,gcc-msm8992"`, it disables unsupported features by setting specific `gcc_msm8994_desc.clks[]` entries to `NULL`, especially UFS-related clocks, one LPASS clock, PCIe1 resources, and `GCC_SYS_NOC_UFS_AXI_CLK`.
   - In the same compatibility branch it swaps frequency tables to the MSM8992-specific versions for `sdcc1_apps_clk_src` and a broad set of BLSP QUP application source clocks.
   - After those mutations it calls `qcom_cc_probe(pdev, &gcc_msm8994_desc)`, which maps registers and registers the clocks, resets, and power domains.
6. The platform driver matches either `"qcom,gcc-msm8992"` or `"qcom,gcc-msm8994"`, and is registered at `core_initcall()` time.

## Dependencies

- Linux clock framework types from `linux/clk-provider.h`.
- Qualcomm clock support headers: `clk-regmap.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, and the common GCC glue in `common.h`.
- Reset and GDSC support through `reset.h` and `gdsc.h`.
- `linux/regmap.h` with a compact 32-bit register map (`max_register = 0x2000`, `fast_io = true`).
- Device-tree binding indices from `dt-bindings/clock/qcom,gcc-msm8994.h`; these indices are used directly when populating `gcc_msm8994_clocks[]`, the reset array, and the GDSC array.

## Integration Points

- Device-tree matching on `"qcom,gcc-msm8992"` and `"qcom,gcc-msm8994"` determines whether the probe path exposes the full 8994 feature set or the reduced 8992 subset.
- Consumer drivers integrate through the common clock provider registered by `qcom_cc_probe()`, using binding IDs for BLSP, PCIe, SDCC, USB, UFS, and other buses/peripherals.
- Reset consumers rely on the GCC reset controller entries for USB3, PCIe PHYs, MSS, and QUSB2.
- Power-domain clients integrate through the four declared GDSCs, especially PCIe, USB3, and UFS blocks that need coordinated power control alongside clock gating.
- The explicit `NULL` placeholders in `gcc_msm8994_clocks[]` are themselves an ABI integration point: the binding namespace remains stable even when this driver intentionally refuses to manage certain legacy IDs.

## Risks

- Probe mutates the static global descriptor and several static `clk_rcg2` rate-table pointers when running on MSM8992. That is acceptable for the expected single controller instance, but it is global mutable state rather than per-instance configuration.
- The MSM8992 compatibility branch appears to assign the 8992 SPI-oriented frequency table to several `*_i2c_apps_clk_src.freq_tbl` members. That may be intentional reuse of a shared QUP source table, but it is a review-sensitive area because the symbol names do not line up intuitively.
- `gcc_msm8994_clocks[]` is long and index-driven; any drift from the dt-binding header would mis-map exported clock IDs or accidentally leave stale `NULL` holes.
- Some clocks are deliberately left as `NULL` for ABI stability. Future maintainers could misread those as omissions rather than intentional non-managed IDs and accidentally break userspace or DTS expectations.
- Because probe prunes large feature groups for MSM8992, tests that only cover MSM8994 can miss regressions in the reduced-variant path.

## Test and Build Signals

- Successful build requires the dt-binding indices, array initializers, and Qualcomm clock helper APIs to stay in sync.
- Probe-time validation is mainly whether `qcom_cc_probe()` successfully registers the descriptor for both compatible strings without failing on pruned `NULL` entries.
- Runtime signal comes from downstream consumers being able to acquire and enable BLSP, SDCC, PCIe, USB, and UFS clocks appropriate to the selected compatible string.
- Variant-specific testing matters: MSM8994 should expose the full UFS and PCIe1-related clock set, while MSM8992 should omit those entries and use the alternate frequency tables without breaking serial/storage clients.
