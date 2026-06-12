# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8917.c

## Purpose

This file describes the Qualcomm MSM8917/MSM8937 TLMM pin controller for the shared `msm_pinctrl` driver. It exposes the SoC's GPIO pads, alternate mux functions, special SDC/QDSD pads, and interrupt register layout to the Linux pinctrl, pinmux, pinconf, GPIO, and IRQ subsystems.

The driver is data-driven. Its only active probe path passes `msm8917_pinctrl` into the common Qualcomm pinctrl core after a device tree match on `qcom,msm8917-pinctrl`.

## Important APIs and Data Structures

- `msm8917_pins[]` lists GPIO pin descriptors and synthetic descriptors for SDC/QDSD pads.
- `DECLARE_MSM_GPIO_PINS(pin)` creates one-pin arrays for each GPIO pingroup.
- `PINGROUP(id, f1, ..., f9)` builds GPIO `struct msm_pingroup` entries with GPIO mode plus nine mux slots. GPIO registers use `0x1000 * id` spacing, with mux bit 2, pull bit 0, drive bit 6, output-enable bit 9, and standard interrupt fields.
- `SDC_PINGROUP(pg_name, ctl, pull, drv)` builds special groups with mux/GPIO/IRQ fields disabled and only pull/drive positions provided.
- `enum msm8917_functions` defines mux IDs for GPIO, BLSP, QDSS, camera, audio, WCSS, UIM, test, power, and clock functions.
- `msm8917_functions[]` maps mux IDs to public function strings and valid group lists.
- `msm8917_groups[]` binds pins to mux alternatives and register metadata. It covers GPIO pingroups 0 through 133, then SDC1, SDC2, and QDSD groups.
- `msm8917_pinctrl` packages the arrays for `msm_pinctrl_probe()` and sets `.ngpios = 134`.

## Control Flow

`arch_initcall(msm8917_pinctrl_init)` registers a platform driver named `msm8917-pinctrl`. The platform bus matches the OF compatible table, then `msm8917_pinctrl_probe()` invokes `msm_pinctrl_probe(pdev, &msm8917_pinctrl)`.

The common core handles all pinctrl operations after probe. This source file contributes no custom request, set-mux, set-config, or IRQ handlers; its control flow is the registration wrapper around static tables. `module_exit()` unregisters the platform driver on unload.

## Dependencies

- Linux platform-driver and OF matching APIs.
- `pinctrl-msm.h` for the shared Qualcomm data model and probe function.
- Device tree compatible `qcom,msm8917-pinctrl`.
- Correct TLMM register map for 134 GPIO blocks spaced by `0x1000`, plus SDC/QDSD control registers at `0x10a000`, `0x109000`, and `0x19c000`.
- The common core must understand `_`/`msm_mux_` placeholders and disabled bit fields used by special groups.

## Integration Points

- Board DTS files consume the group and function names defined here. Notable function families include `blsp_spi1` through `blsp_spi8`, `blsp_uart*`, `blsp_i2c*`, QDSS trace/CTI, CCI/camera, MI2S, WCSS, UIM, SSBI, and clock/test functions.
- GPIO consumers see 134 GPIOs; synthetic pins 134 through 146 are SDC/QDSD pinconf-only pins.
- MMC/eMMC integration uses `sdc1_clk`, `sdc1_cmd`, `sdc1_data`, `sdc1_rclk`, `sdc2_clk`, `sdc2_cmd`, and `sdc2_data`.
- QDSD integration uses `qdsd_clk`, `qdsd_cmd`, and `qdsd_data0` through `qdsd_data3`.
- IRQ integration is inherited from the common core using interrupt fields supplied by each GPIO `PINGROUP`.

## Risks

- MSM8917 has more GPIO pingroups than MSM8916 and includes SDC1 return clock support. Copying MSM8916 assumptions into this table would lose valid pins or configure the wrong synthetic IDs.
- Function table and group table ordering must remain synchronized with `enum msm8917_functions`; otherwise macro-expanded `msm_mux_*` integers point at incorrect names.
- Placeholder `_` mux entries expand through the same mechanism as real functions. Incorrect placeholder handling would turn unused slots into selectable functions or break compilation.
- `.ngpios = 134` must remain below the SDC/QDSD synthetic pin IDs. Raising it accidentally would expose non-GPIO pads as GPIOs.
- The module metadata uses `MODULE_LICENSE("GPL")`, while nearby drivers often use `GPL v2`; build policy or licensing audits may flag this difference even though it does not affect runtime.

## Test and Build Signals

- Build should compile this file without unresolved `msm_mux_*` identifiers, which catches many enum/table mismatches.
- Boot should show the `msm8917-pinctrl` driver binding to `qcom,msm8917-pinctrl` and registering 134 GPIOs.
- Device-tree pinctrl state validation should verify every referenced group/function string exists.
- Runtime smoke coverage should include GPIO direction/value, GPIO interrupts, BLSP bus muxing, SDC1 with return clock, SDC2, and QDSD pull/drive configuration.
- Regression checks should inspect `/sys/kernel/debug/pinctrl/` when available to confirm group/function names and mux alternatives match expected board states.
