# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8994.c

## Purpose

This file is the Qualcomm MSM8994/MSM8992 TLMM pin controller description. It provides the static pin, function, group, register, GPIO, and IRQ metadata needed by the common Qualcomm `msm_pinctrl` driver.

Unlike several nearby TLMM drivers, its GPIO register offsets use a compact `0x10` stride from base `0x1000`, and its GPIO `PINGROUP` macro supports eleven alternate mux entries plus GPIO mode.

## Important APIs and Data Structures

- `PINGROUP(id, f1, ..., f11)` creates GPIO `struct msm_pingroup` entries with twelve function slots including GPIO mode. It computes control, IO, interrupt config, and interrupt status registers as `0x1000 + 0x10 * id`, `0x1004 + 0x10 * id`, `0x1008 + 0x10 * id`, and `0x100c + 0x10 * id`.
- `SDC_PINGROUP(pg_name, ctl, pull, drv)` creates special SDC groups with unsupported mux/GPIO/IRQ fields set to `-1`; pull and drive fields remain active.
- `msm8994_pins[]` lists GPIO descriptors and synthetic SDC descriptors.
- SDC synthetic pin IDs are 146 through 155: SDC1 includes `rclk`, `clk`, `cmd`, and `data`; SDC2 and SDC3 include `clk`, `cmd`, and `data`.
- `DECLARE_MSM_GPIO_PINS(pin)` creates one-pin arrays used by GPIO groups.
- `enum msm8994_functions`, `msm8994_functions[]`, and `msm8994_groups[]` define mux IDs, public function mappings, and the per-pin register/mux table.
- `msm8994_pinctrl` uses `NUM_GPIO_PINGROUPS 146`, so only GPIO groups 0 through 145 are registered as GPIO lines.

## Control Flow

`msm8994_pinctrl_init()` is registered with `arch_initcall()` and registers the platform driver. The OF match table accepts both `qcom,msm8992-pinctrl` and `qcom,msm8994-pinctrl`. Probe calls `msm_pinctrl_probe(pdev, &msm8994_pinctrl)`.

All pinctrl, GPIO, and IRQ behavior after probe is implemented by the common Qualcomm core using the tables in this file. Module exit unregisters the platform driver.

## Dependencies

- Linux module, OF, and platform-device APIs.
- Shared Qualcomm pinctrl definitions from `pinctrl-msm.h`.
- Device tree compatible `qcom,msm8992-pinctrl` or `qcom,msm8994-pinctrl`.
- TLMM register layout with compact `0x10` per-GPIO stride, unlike `0x1000`-stride drivers.
- Fixed SDC control offsets: `0x2044` for SDC1, `0x2048` for SDC2, and `0x206c` for SDC3.

## Integration Points

- Device tree states consume the group/function strings in this file for MSM8992 and MSM8994 boards.
- GPIO users receive 146 GPIO lines from the common core.
- MMC/eMMC and SD integrations use special SDC1, SDC2, and SDC3 groups for pull/drive configuration.
- Major mux families include BLSP instances 1 through 12, HDMI, PCIe, UIM, QDSS trace/CTI, camera clocks and CCI, MI2S/slimbus/audio, TSIF, GP clocks/PDM, modem/GPS/navigation timing, and LTE/GSM signals.
- GPIO IRQ routing uses the bit positions supplied in each `PINGROUP`, including `intr_target_kpss_val = 4`.

## Risks

- The compact register stride is easy to confuse with the `0x1000 * id` layout used in other Qualcomm pinctrl files. Applying the wrong macro pattern would corrupt all register accesses.
- The OF table supports both MSM8992 and MSM8994. Any future split must preserve compatibility for existing device trees.
- `PINGROUP` has eleven alternate function parameters. Function-selector positions are hardware-visible, so inserting or deleting entries changes mux values.
- `.ngpios = 146` must stay below synthetic SDC pin IDs. Raising it would expose SDC pads as GPIOs.
- SDC groups have no GPIO or interrupt fields. Common-core changes around negative bit positions could affect them.
- The function catalog is large and dense; enum order, function arrays, and group lists must remain synchronized.

## Test and Build Signals

- Successful compilation verifies macro-expanded `msm_mux_*` names exist and `PINGROUP` arity is correct.
- Boot on either MSM8992 or MSM8994 device trees should bind this driver and register 146 GPIOs.
- Pinctrl debugfs should show `sdc1_*`, `sdc2_*`, and `sdc3_*` groups as non-GPIO pin groups.
- Runtime checks should cover GPIO IRQs, BLSP muxing, HDMI or PCIe pins where available, QDSS/debug muxes, and all used SDC bus pad configurations.
- Device-tree validation should confirm no board references stale group/function names.
