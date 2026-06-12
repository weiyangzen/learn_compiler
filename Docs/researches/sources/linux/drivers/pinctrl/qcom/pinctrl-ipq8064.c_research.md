# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq8064.c

## Purpose

This file describes the older Qualcomm IPQ8064 pin controller to the shared MSM pinctrl framework. It covers GPIO pins 0-68 plus SDC3 pins 69-71, with separate group macros for normal GPIO-backed TLMM pads and SDC-specific pads whose pull/drive fields live in shared SD controller-style registers.

## Important APIs/Data Structures

- `ipq8064_pins[]` declares GPIO_0 through GPIO_68 and named SDC3 pins `SDC3_CLK`, `SDC3_CMD`, and `SDC3_DATA`.
- `DECLARE_IPQ_GPIO_PINS()` creates per-GPIO pin arrays.
- The normal `PINGROUP()` macro builds `struct msm_pingroup` entries for GPIO pads, including separate interrupt target registers at `0x400 + 0x4 * id`, target bit 0, and KPSS target value 4. This differs from newer IPQ tables that encode interrupt target bits in the interrupt config register.
- `SDC_PINGROUP()` creates non-GPIO groups for SDC3 clock, command, and data pads with mux/IO/IRQ fields disabled and only pull/drive offsets populated.
- `enum ipq8064_functions`, `*_groups[]`, and `ipq8064_functions[]` expose functions such as GSBI, RGMII, NAND, SDC, PCIe, SATA, USB HSIC, TSIF, MI2S, PDM, SPDIF, NSS SPI, and MDIO.
- `ipq8064_groups[]` combines GPIO groups and SDC groups.
- `ipq8064_pinctrl` sets `.ngpios = NUM_GPIO_PINGROUPS`, where `NUM_GPIO_PINGROUPS` is 69, so the SDC pins are pinctrl groups but not GPIO lines.

## Control Flow

`arch_initcall(ipq8064_pinctrl_init)` registers a platform driver named `ipq8064-pinctrl`. OF matching on `qcom,ipq8064-pinctrl` invokes `ipq8064_pinctrl_probe()`, which forwards the static SoC data to `msm_pinctrl_probe()`. `ipq8064_pinctrl_exit()` unregisters the platform driver. All runtime operations are provided by the shared MSM pinctrl core.

## Dependencies

The file depends on Linux module, OF, platform-device headers, and `pinctrl-msm.h`. It relies on common MSM pinctrl support for both normal GPIO `struct msm_pingroup` entries and special non-GPIO groups with disabled mux/IRQ fields. The interrupt target register layout is specific to this older SoC and is encoded directly in the normal group macro.

## Integration Points

The external binding is `compatible = "qcom,ipq8064-pinctrl"`. Board DTS pinctrl states use the function and group names in this file for GSBI serial, RGMII/MDIO networking, NAND/SDC storage, PCIe control pins, SATA, USB HSIC, TSIF, MI2S/PDM audio, SPDIF, and NSS SPI. GPIO consumers only see the first 69 pins; the SDC3 groups are intended for pinconf of dedicated storage pads rather than generic GPIO use.

## Risks

This file has more layout variation than the newer IPQ TLMM drivers. The separate interrupt target register and KPSS target value 4 must be preserved. The SDC groups intentionally set many fields to `-1`; using them as normal GPIOs or assigning mux operations to them would be wrong. Because pin descriptors include 72 pins but `.ngpios` is 69, reviewers should distinguish pinctrl-only SDC pads from GPIO pads. Incorrect mux order can affect legacy peripherals such as GSBI and NAND where board designs are sensitive to exact pad assignments.

## Test/Build Signals

Build should validate the normal and SDC group macros and emit the OF module table. Runtime signals include probe through `qcom,ipq8064-pinctrl`, registration of 69 GPIO lines, availability of SDC3 pinconf groups, correct function selection for GSBI/RGMII/NAND/PCIe/USB/TSIF/audio groups, and GPIO IRQ delivery using the older separate interrupt target registers.
