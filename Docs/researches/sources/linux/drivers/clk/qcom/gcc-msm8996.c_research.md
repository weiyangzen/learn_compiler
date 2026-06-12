# Research: sources/linux/drivers/clk/qcom/gcc-msm8996.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the MSM8996 SoC. It models the GCC block as a large static description of PLLs, root clock generators, branch gates, resets, and power domains, then registers that description with the common Qualcomm clock-controller helpers during platform-driver probe.

## Important APIs and Data Structures
- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct clk_fixed_factor` define the top-level clock roots such as `gpll0_early`, `gpll0`, `gpll4_early`, `gpll4`, the external `xo`, and the exported divided variant `gpll0_early_div`.
- `struct clk_rcg2` instances provide programmable sources and rate tables for peripherals including USB, SDCC, BLSP QUP/UART, PDM, TSIF, PCIe, UFS, and QSPI.
- `struct clk_branch` instances gate consumer-facing clocks and encode halt behavior with flags such as `BRANCH_HALT_DELAY`, `BRANCH_HALT_SKIP`, and `BRANCH_HALT_VOTED`.
- `struct gdsc` instances describe power domains for aggregation fabric, LPASS votes, USB3, PCIe, and UFS.
- `static struct clk_regmap *gcc_msm8996_clocks[]` maps dt-binding clock IDs to the corresponding regmap-backed clock objects; `gcc_msm8996_hws` exports additional `clk_hw` handles.
- `static const struct qcom_reset_map gcc_msm8996_resets[]` maps reset IDs to GCC register offsets.
- `static const struct qcom_cc_desc gcc_msm8996_desc` is the aggregate descriptor consumed by the Qualcomm common clock registration helpers.
- Probe uses `qcom_cc_map()`, `regmap_update_bits()`, and `qcom_cc_really_probe()` to map registers, apply a required hardware bit, and publish the controller.

## Control Flow
The file is mostly declarative. Initialization begins at `core_initcall(gcc_msm8996_init)`, which registers a `platform_driver` matching `qcom,gcc-msm8996`. When the device appears, `gcc_msm8996_probe()` maps the GCC register block with `qcom_cc_map()`. After mapping, it sets `BIT(21)` in register `0x52008` so `hmss_ahb_clk` can be hardware-gated in low-power modes. It then calls `qcom_cc_really_probe()` with `gcc_msm8996_desc`, which walks the prebuilt clock, reset, GDSC, and `clk_hw` tables and registers them with the kernel clock and reset frameworks.

At runtime, clock consumers interact with the exported IDs from `dt-bindings/clock/qcom,gcc-msm8996.h`. Rate changes flow through `clk_rcg2` tables, branch enables flow through `clk_branch` gate registers, and reset or power-domain requests are serviced through the reset map and GDSC arrays.

## Dependencies
- Linux common clock framework headers such as `clk-provider.h`, plus Qualcomm-specific helpers from `common.h`, `clk-regmap.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- `regmap` for MMIO-backed register access.
- `platform_device`, `of`, and `module` infrastructure for device-tree discovery and driver lifecycle.
- The device-tree binding constants from `dt-bindings/clock/qcom,gcc-msm8996.h`.

## Integration Points
- Device tree integration is through the `qcom,gcc-msm8996` compatible string.
- Peripheral drivers depend on the clock IDs, reset IDs, and GDSC IDs exported by this controller to acquire bus, core, PHY, and sleep/reference clocks.
- The descriptor includes both `clks` and `clk_hws`, so some internal roots are intentionally exported as `clk_hw` providers in addition to the normal regmap-backed clock table.
- The file integrates with Qualcomm shared probe helpers rather than performing per-clock registration manually.

## Risks
- The file is table-heavy and index-driven, so mistakes in dt-binding IDs, parent maps, or reset offsets can silently route the wrong clock or reset line to a consumer.
- `gcc_msm8996_probe()` does not check the return value of `regmap_update_bits()`. If the low-power HMSS AHB configuration write fails, the driver still proceeds to full registration.
- Mixed halt semantics (`DELAY`, `SKIP`, `VOTED`) increase the risk of subtle bring-up bugs if a branch definition uses the wrong polling model for its hardware block.
- Large manually curated frequency tables and branch inventories are vulnerable to SoC-specific copy/paste drift, especially across similar BLSP, PCIe, and UFS instances.

## Test/Build Signals
- The source has no inline self-tests or debug assertions; confidence is primarily compile-time and integration-time.
- The driver is structurally consistent with Qualcomm GCC patterns: one descriptor, one OF match table, one probe path, and `MODULE_DEVICE_TABLE`/`MODULE_ALIAS` metadata.
- `ARRAY_SIZE()` is used pervasively for clocks, resets, GDSCs, and parent lists, which reduces count-mismatch errors during compilation.
- Successful build signals are mostly type-level: each `clk_*` object must satisfy the common clock framework initializers, and all descriptor members must resolve correctly.
- Runtime registration depends on probe success plus correct MMIO access to the declared `max_register` range (`0x8f010`).
