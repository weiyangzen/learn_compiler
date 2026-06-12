# Research: sources/linux/drivers/clk/qcom/gcc-msm8916.c

## Purpose

This file implements the Global Clock Controller (GCC) driver for the Qualcomm MSM8916 platform. It describes the SoC's root PLLs, rate-generating clock sources, gate clocks, reset lines, and power domains, then registers them with the common Qualcomm clock controller framework. The driver acts as the authoritative per-SoC topology table that lets downstream device drivers request named clocks, resets, and GDSCs through the Linux common clock and reset frameworks.

## Important APIs and Data Structures

- `struct clk_pll` and `struct clk_regmap` model the always-on and vote-controlled PLL roots such as `gpll0`, `gpll1`, `gpll2`, and `bimc_pll`, plus their matching vote clocks. These definitions bind hardware register offsets like `mode_reg`, `l_reg`, and `status_reg` to generic Qualcomm PLL operations such as `clk_pll_ops` and `clk_pll_vote_ops`.
- `struct parent_map` and `struct clk_parent_data` arrays encode mux selections and external dependencies. The file defines multiple parent sets combining board XO, sleep clock, BIMC PLL, display DSI PLL outputs, and external audio clocks. These arrays are reused by many `clk_rcg2` instances.
- `struct freq_tbl` tables plus `struct clk_rcg2` objects define programmable root clock generators for buses and functional blocks. Examples include `apss_ahb_clk_src`, camera CSI/VFE/JPEG clocks, BLSP UART/I2C/SPI clocks, SDCC clocks, GPU clocks, multimedia clocks, and ultra-audio clocks. The tables express supported output rates as parent/divider/M/N combinations via `F(...)` macros.
- `struct clk_branch` objects represent gate clocks that feed consumers after a source clock has been selected. Most exported consumer-visible GCC clocks are branch clocks with `clk_branch2_ops`, `halt_reg`, and `CLK_SET_RATE_PARENT`, so enabling them can propagate rate requests to upstream `clk_rcg2` sources.
- `struct gdsc` definitions (`venus_gdsc`, `mdss_gdsc`, `jpeg_gdsc`, `vfe_gdsc`, `oxili_gdsc`) describe power domains exposed through the generic GDSC framework.
- `gcc_msm8916_clocks[]`, `gcc_msm8916_resets[]`, and `gcc_msm8916_gdscs[]` are the main registration tables. They map dt-binding IDs to the previously declared clock, reset, and power-domain objects.
- `struct qcom_cc_desc gcc_msm8916_desc` packages the regmap configuration and all exported resources for `qcom_cc_probe`.

## Control Flow

Driver initialization follows the standard Qualcomm clock-controller pattern:

1. `gcc_msm8916_init()` registers `gcc_msm8916_driver` through `core_initcall`, so the driver is available early during boot.
2. Device-tree matching uses `gcc_msm8916_match_table` and only accepts `qcom,gcc-msm8916`.
3. `gcc_msm8916_probe()` first registers two board-level input clocks with helper APIs:
   - `qcom_cc_register_board_clk(dev, "xo_board", "xo", 19200000)` publishes the fixed 19.2 MHz crystal input expected by many parent tables.
   - `qcom_cc_register_sleep_clk(dev)` publishes the sleep clock used by low-speed mux selections.
4. The probe function then hands control to `qcom_cc_probe(pdev, &gcc_msm8916_desc)`, which uses `gcc_msm8916_desc` to map registers, register all clock providers, register resets, and expose GDSCs.

At runtime, rate selection generally flows from a consumer-facing `clk_branch` back to an upstream `clk_rcg2` because many branch clocks are created with `CLK_SET_RATE_PARENT`. Each `clk_rcg2` uses its `freq_tbl` and `parent_map` to program a command RCGR register, while PLL vote clocks or fixed parent inputs provide the underlying source frequency.

## Dependencies

- Linux clock framework headers and Qualcomm clock helpers:
  - `clk-regmap.h`
  - `clk-pll.h`
  - `clk-rcg.h`
  - `clk-branch.h`
  - `common.h`
- Reset and power-domain support:
  - `reset.h`
  - `gdsc.h`
  - `linux/reset-controller.h`
- Device-tree bindings:
  - `dt-bindings/clock/qcom,gcc-msm8916.h`
  - `dt-bindings/reset/qcom,gcc-msm8916.h`
- Platform and regmap infrastructure:
  - `linux/platform_device.h`
  - `linux/regmap.h`
  - `linux/of.h`

The source assumes external providers exist for optional display and audio parents such as `dsi0pll`, `dsi0pllbyte`, `ext_pri_i2s`, `ext_sec_i2s`, and `ext_mclk`. Those dependencies are represented only as parent names in this file.

## Integration Points

- Device tree integration is centered on `compatible = "qcom,gcc-msm8916"`. Consumer drivers retrieve clocks and resets by the integer IDs defined in the dt-binding headers, which index into `gcc_msm8916_clocks[]` and `gcc_msm8916_resets[]`.
- Camera, display, crypto, storage, USB, BLSP serial/I2C/SPI, GPU, APSS, BIMC, and audio subsystems all integrate through named GCC branch clocks defined here. The file’s large registration table is effectively the contract between this controller and peripheral drivers.
- GDSC power domains integrate with multimedia clients through `gcc_msm8916_gdscs[]`, exposing domains for Venus, MDSS, JPEG, VFE, and Oxili.
- Reset integration is broad: `gcc_msm8916_resets[]` exposes block control registers for bus fabrics, USB, SDCC, camera, display, GPU, SMMU/TBU/TCU blocks, and audio/peripheral controllers.

## Risks

- The file is largely declarative, so correctness depends on register offsets, halt bits, parent maps, and frequency tables exactly matching hardware. A single bad register constant can silently break one peripheral clock path.
- Many clocks rely on `CLK_SET_RATE_PARENT`, which means a consumer request can reprogram shared upstream sources. Incorrect parent sharing assumptions may create cross-device interference or unexpected rate changes.
- Optional parents such as DSI PLL outputs and external audio clocks are referenced by name only. If the corresponding providers are absent or differently named in the platform description, some clock paths will remain unusable.
- The clock namespace is large and heterogeneous. Integration mistakes in the dt-binding IDs or registration arrays could cause consumers to obtain the wrong clock object without obvious compile-time failures.
- GDSC and reset coverage is extensive but static. If a downstream peripheral sequence expects additional power or reset ordering beyond what generic frameworks provide, failures would surface only during runtime bring-up.

## Test/Build Signals

- Build-time signal comes from successful compilation of this driver against the Qualcomm clock framework and the MSM8916 dt-binding headers. The file uses standard kernel registration patterns and does not define standalone tests.
- Structural confidence signals in the source include:
  - one `qcom_cc_desc` that consistently ties together clocks, resets, and GDSCs;
  - a bounded `regmap_config` with `max_register = 0x80000`;
  - explicit `MODULE_DEVICE_TABLE`, `core_initcall`, and `module_exit` plumbing.
- Runtime validation would depend on booting an MSM8916 device tree that instantiates `qcom,gcc-msm8916`, then verifying that dependent peripherals can prepare/enable their clocks, deassert resets, and attach to the listed GDSCs. No dedicated self-test logic exists in this file.
