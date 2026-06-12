# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8998.c

## Purpose

This file provides the Qualcomm MSM8998 TLMM pinctrl SoC description. It enumerates MSM8998 pins, mux functions, per-pin group mux choices, regional register bases, SD-card pads, a UFS reset pad, and MPM wake IRQ mappings, then wires the data into the shared Qualcomm MSM pinctrl framework.

## Important APIs/Data Structures

- `msm8998_pins[]` declares 154 pinctrl-visible pins: GPIO 0 through GPIO 149, SDC2_CLK/CMD/DATA, and UFS_RESET.
- Region constants `NORTH`, `WEST`, and `EAST` encode the base offsets used by different GPIO banks.
- `PINGROUP(id, base, ...)` builds each regular GPIO group with a per-bank base plus `0x1000 * id`, standard TLMM mux/pull/drive/output bits, and interrupt target value 3.
- `SDC_QDSD_PINGROUP()` defines SDC2-only pads with no mux, GPIO, or IRQ support and with pull/drive fields at the supplied register offset.
- `UFS_RESET()` defines a special reset pad with output control at a dedicated register offset and no mux or IRQ fields.
- `enum msm8998_functions`, many `*_groups[]` arrays, and `msm8998_functions[]` define supported mux functions, including BLSP variants, camera CCI, QDSS, phase flags, HDMI/eDP, PCIe, UIM, TSIF, audio, QLink, WLAN ADC, and UFS-related control.
- `msm8998_groups[]` is the main hardware mux table and assigns each GPIO to a tile base plus up to nine alternate functions after GPIO mode.
- `msm8998_mpm_map[]` maps wake-capable GPIOs to MPM wake interrupt numbers.
- `msm8998_pinctrl` packages pins, functions, groups, GPIO count, and wake map for the shared core.

## Control Flow

At architecture init time, `msm8998_pinctrl_init()` registers the platform driver. A device-tree node compatible with `qcom,msm8998-pinctrl` binds to `msm8998_pinctrl_driver`, whose probe calls `msm_pinctrl_probe(pdev, &msm8998_pinctrl)`. The common MSM pinctrl core then owns the runtime control path for muxing, configuration, GPIO operations, and interrupts. Module exit unregisters the driver.

## Dependencies

The file depends on Linux platform driver and OF matching infrastructure and the local `pinctrl-msm.h` API. Runtime behavior depends on the shared `msm_pinctrl_probe()` implementation and the data model provided by `struct msm_pingroup`, `struct msm_pinctrl_soc_data`, and `struct msm_gpio_wakeirq_map`.

## Integration Points

- Device trees select this driver through `compatible = "qcom,msm8998-pinctrl"`.
- Pin states consume string names from `msm8998_pins[]`, `msm8998_groups[]`, and `msm8998_functions[]`, such as `gpio31`, `blsp_uart2_a`, `qdss`, `sdc2_clk`, or `ufs_reset`.
- The common driver exposes `.ngpios = 150`; the four extra SDC/UFS pin descriptors are pinctrl-only groups.
- The `NORTH`/`WEST`/`EAST` base offsets are critical for integration with the SoC TLMM register map because the same GPIO number spacing is applied under different regional bases.
- Wake IRQ integration is driven by `msm8998_mpm_map[]`, which the common interrupt code uses for wake routing.

## Risks

- Regional base assignment mistakes are high impact: the GPIO number can be correct while the register write targets the wrong TLMM bank.
- `UFS_RESET()` is not a normal GPIO mux group. Incorrectly adding mux or interrupt fields would cause invalid configuration behavior.
- The mux table uses `_` placeholders for unavailable functions. The placeholder enum must remain last/sentinel-like and all function slots must match the hardware mux encoding.
- Function names with `_a`/`_b` suffixes distinguish alternate wiring for the same BLSP blocks; collapsing them would break device-tree pin selection.
- `.ngpios` must not include SDC2 or UFS_RESET descriptors, or users could try to request non-GPIO pads through gpiolib.

## Test/Build Signals

- A kernel build that includes this driver should catch missing `msm_mux_*` enum entries and malformed group initializers.
- Device-tree validation should ensure only listed group/function names are referenced under the MSM8998 TLMM compatible.
- Runtime probe should register `msm8998-pinctrl`, expose 150 GPIO lines, and include pinctrl groups for SDC2 and UFS reset.
- Hardware validation should exercise at least one GPIO from each regional base, SDC2 pad configuration, UFS reset output behavior, and suspend wake for mapped GPIOs.
