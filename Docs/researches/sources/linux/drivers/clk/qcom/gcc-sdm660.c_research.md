# Research: sources/linux/drivers/clk/qcom/gcc-sdm660.c

## Purpose

This file implements the Qualcomm Global Clock Controller (GCC) driver for the SDM630/SDM660 family. It describes the SoC's root PLLs, clock source multiplexers, branch gates, reset lines, and power domains, then exposes them through the common QCOM clock-controller framework so consumers can request clocks by the DT binding IDs from `qcom,gcc-sdm660.h`.

## Important APIs and Data Structures

- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct clk_fixed_factor` model the primary roots: `gpll0`, `gpll1`, `gpll4`, their `*_early` forms, divide-by-2 helpers, and the `xo` fixed source.
- `struct parent_map` and `struct clk_parent_data` tables define the legal mux inputs for each root clock generator. The file uses repeated parent sets such as XO, sleep clock, GPLL0, GPLL1, GPLL4, and the early-divided variants.
- `struct freq_tbl` plus `struct clk_rcg2` describe programmable source clocks for BLSP QUP/UART blocks, GP timers, HMSS, PDM, QSPI, SDCC, UFS, and USB.
- `struct clk_branch` instances gate the downstream bus and functional clocks exported to consumers.
- `struct gdsc` instances (`ufs_gdsc`, `usb_30_gdsc`, `pcie_0_gdsc`, and ADSP vote domains) represent collapsible power domains integrated into GCC.
- `gcc_sdm660_clocks[]` is the main exported clock lookup table, while `gcc_sdm660_hws[]` exposes non-`clk_regmap` hardware clocks such as fixed factors and PLL-derived hardware-only handles.
- `struct qcom_reset_map gcc_sdm660_resets[]`, `struct regmap_config gcc_sdm660_regmap_config`, and `struct qcom_cc_desc gcc_sdm660_desc` package the driver for the shared probe helpers.
- Core helper APIs are `qcom_cc_map()`, `regmap_update_bits()`, and `qcom_cc_really_probe()`.

## Control Flow

The file is mostly declarative. During boot, `core_initcall_sync(gcc_sdm660_init)` registers `gcc_sdm660_driver`. When a DT node compatible with `qcom,gcc-sdm630` or `qcom,gcc-sdm660` appears, `gcc_sdm660_probe()` runs:

1. `qcom_cc_map()` maps the controller registers using `gcc_sdm660_desc`.
2. The probe sets bit 21 at register `0x52008` so `hmss_ahb_clk` may be hardware-gated in low-power modes.
3. `qcom_cc_really_probe()` registers every clock, reset, GDSC, and hardware clock in the descriptor with the common clock framework.

After registration, consumers reach this driver through the DT clock IDs, reset IDs, or power-domain IDs rather than by direct function calls.

## Dependencies

- Linux clock framework headers such as `clk-provider.h` and Qualcomm clock helper headers `common.h`, `clk-regmap.h`, `clk-alpha-pll.h`, `clk-rcg.h`, and `clk-branch.h`.
- Reset and power-domain support from `reset.h`, `reset-controller.h`, and `gdsc.h`.
- `regmap` infrastructure for MMIO register access.
- DT binding constants from `dt-bindings/clock/qcom,gcc-sdm660.h`.

## Integration Points

- Device tree integration is through the compatible strings `qcom,gcc-sdm630` and `qcom,gcc-sdm660`.
- Downstream Linux drivers consume clock, reset, and GDSC IDs defined by the associated binding header and backed by `gcc_sdm660_clocks[]`, `gcc_sdm660_resets[]`, and `gcc_sdm660_gdscs[]`.
- The ADSP vote GDSCs and SMMU-related branch clocks indicate integration with remote subsystems that do not live in this file but depend on these GCC votes being registered correctly.
- The UFS, USB3, SDCC, BLSP, GPU, HMSS, and MSS branches form the handoff point between this controller and the peripheral drivers for those IP blocks.

## Risks

- The file hardcodes a large set of register offsets and parent selections. Any mismatch with the actual hardware revision can silently produce broken or unstable clocks.
- The explicit low-power tweak in probe (`HMSS_AHB_CLK_SLEEP_ENA`) is behaviorally significant; if changed incorrectly it can break suspend/resume or CPU-cluster bus access.
- Several clocks depend on early-divided PLL paths and mux index tables. Parent-map mistakes are easy to make and hard to detect until a specific peripheral requests a problematic rate.
- There is no variant split between SDM630 and SDM660 beyond the compatible table, so the file assumes a close enough shared register layout.

## Test and Build Signals

- Build-time signal comes from successful compilation against Qualcomm clock framework types and the SDM660 DT binding header.
- Runtime registration signal is whether `qcom_cc_really_probe()` succeeds and the platform driver binds during early boot via `core_initcall_sync`.
- The file contains no self-tests or inline validation. Practical validation comes from boot logs plus functional testing of affected peripherals like BLSP serial buses, storage, UFS, and USB.
- Module metadata is present (`MODULE_LICENSE`, `MODULE_DESCRIPTION`), but the init path is built for early platform registration rather than standalone test execution.
