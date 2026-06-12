# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8996.c

## Purpose

This file is the Qualcomm MSM8996 TLMM pinctrl data driver. It does not implement generic pinctrl algorithms; instead it describes the MSM8996 pin inventory, mux functions, pin groups, register offsets, interrupt bit positions, SD-card special pads, and GPIO-to-MPM wake interrupt routing, then registers that SoC description with the shared Qualcomm MSM pinctrl core.

## Important APIs/Data Structures

- `msm8996_pins[]` lists 157 pinctrl-visible pins: GPIO 0 through GPIO 149 plus SDC1/SDC2 pads and SDC1_RCLK.
- `DECLARE_MSM_GPIO_PINS()` creates one `unsigned int` pin array per GPIO group so each GPIO can be exposed as a single pinctrl group.
- `enum msm8996_functions` defines mux IDs such as BLSP UART/SPI/I2C/UIM, CCI, MI2S, QDSS, HDMI, PCIe, UIM, QSPI, TSIF, SD-card, and diagnostic/test functions.
- Per-function `*_groups[]` arrays bind function names to the GPIO group names they can use; `msm8996_functions[]` converts those tables into `struct pinfunction` entries through `MSM_PIN_FUNCTION()` and `MSM_GPIO_PIN_FUNCTION(gpio)`.
- `PINGROUP(id, ...)` builds a `struct msm_pingroup` for regular GPIOs, using 0x1000-byte spacing from `REG_BASE` and the standard TLMM bit layout: mux bit 2, pull bit 0, drive bit 6, output enable bit 9, input bit 0, output bit 1, and interrupt control bits 0 through 5.
- `SDC_QDSD_PINGROUP()` describes non-GPIO SDC pads with only pull and drive-strength programming and disabled mux/GPIO/IRQ fields.
- `msm8996_mpm_map[]` maps selected TLMM GPIO numbers to MPM wake IRQ numbers.
- `msm8996_pinctrl` is the `struct msm_pinctrl_soc_data` handed to `msm_pinctrl_probe()`.

## Control Flow

The module registers `msm8996_pinctrl_driver` at `arch_initcall()`. Device-tree matching on `qcom,msm8996-pinctrl` invokes `msm8996_pinctrl_probe()`, which calls the shared `msm_pinctrl_probe(pdev, &msm8996_pinctrl)`. From that point the common driver uses the arrays in `msm8996_pinctrl` to register pins, functions, groups, GPIO ranges, and wake IRQ handling. Module exit unregisters the platform driver.

## Dependencies

The file includes only Linux module, OF, and platform-device headers plus local `pinctrl-msm.h`. It depends on the shared Qualcomm MSM pinctrl core for all runtime operations, including parsing device-tree pin configurations, applying mux/pull/drive settings, exposing GPIOs, and interrupt support. Macro helpers such as `PINCTRL_PIN`, `PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, and the fields of `struct msm_pingroup`/`struct msm_pinctrl_soc_data` come from the pinctrl core headers and local MSM implementation.

## Integration Points

- Device trees bind to this driver with `compatible = "qcom,msm8996-pinctrl"`.
- Board pinctrl states reference group names like `gpio57`, `sdc1_clk`, or `sdc2_data` and function names from `msm8996_functions[]`.
- The common Qualcomm pinctrl core consumes `.ngpios = 150`, so only GPIO 0 through GPIO 149 are GPIO-controller lines; SDC-only pads are pinctrl pads but not GPIO lines.
- Wake-capable GPIOs integrate through `msm8996_mpm_map[]`, allowing the interrupt path to route configured wake sources to MPM indices.
- SD/eMMC controllers depend on the SDC pad groups for pull and drive-strength programming separate from normal GPIO muxing.

## Risks

- The GPIO register layout is encoded entirely in the `PINGROUP()` macro; an incorrect `REG_SIZE`, bit offset, or mux order changes hardware programming for many pins at once.
- The function enum, `*_groups[]` tables, and `PINGROUP()` function slots must stay synchronized. A misspelled function token can compile if it maps to a valid enum but expose an incorrect mux choice to device tree.
- SDC groups intentionally disable mux, GPIO, and interrupt fields. Treating them like normal GPIO groups would make the common core touch invalid registers or bits.
- `.ngpios` must remain 150 even though the pin descriptor table has 157 entries; increasing it to include SDC pads would expose non-GPIO pads as GPIO lines.
- Wake IRQ mappings are board- and SoC-specific. Wrong GPIO-to-MPM indices can silently break suspend wake behavior.

## Test/Build Signals

- A successful kernel build for the Qualcomm pinctrl objects should compile this file with `pinctrl-msm.h` and catch missing mux enum symbols or malformed initializers.
- Device-tree validation should use the exact compatible string and only request function/group combinations present in the tables.
- Runtime probe should log/register an `msm8996-pinctrl` platform driver and expose 150 GPIOs plus the pinctrl groups.
- Functional smoke tests should cover muxing for common BLSP, CCI, MI2S, HDMI/PCIe, QSPI, and SDC pads, plus GPIO interrupt and suspend wake on GPIOs present in `msm8996_mpm_map[]`.
