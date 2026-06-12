# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm.h

## Purpose
This header defines the shared data contract between Qualcomm MSM/TLMM SoC pinctrl table files and the `pinctrl-msm.c` core. It contains helper macros for declaring pin functions, the pingroup layout, wake IRQ map format, SoC data container, exported PM ops, and the common probe function.

## Important APIs and Data Structures
- `APQ_PIN_FUNCTION`, `IPQ_PIN_FUNCTION`, `MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, and `QCA_PIN_FUNCTION` create indexed `PINCTRL_PINFUNCTION` or GPIO pinfunction entries from naming conventions.
- `struct msm_pingroup` describes a group name/pin list, mux function IDs, register offsets, tile index, mux/pull/drive/open-drain/output/input bits, optional eGPIO fields, and interrupt routing/status/detection/wakeup fields.
- `struct msm_gpio_wakeirq_map` maps a GPIO number to a wake-controller interrupt number.
- `struct msm_pinctrl_soc_data` aggregates pin descriptors, function arrays, group arrays, GPIO count, optional tile names, reserved GPIOs, wake IRQ data, errata flags, and virtual GPIO/eGPIO function indices.
- `msm_pinctrl_dev_pm_ops` and `msm_pinctrl_probe()` are the exported integration points for SoC platform drivers.

## Control Flow
The header has no executable control flow. Its fields drive control flow in `pinctrl-msm.c`: probe uses `msm_pinctrl_soc_data`, muxing uses `msm_pingroup.funcs` and mux bits, pinconf uses pull/drive/output fields, GPIO uses IO/output-enable fields, IRQ setup uses interrupt fields, and wake delegation uses `msm_gpio_wakeirq_map`.

## Dependencies
It includes Linux PM/types and pinctrl descriptor headers and forward-declares `platform_device` and `pinctrl_pin_desc`. It assumes users include the appropriate Linux module/platform headers in their C files and that enum names follow each macro's required prefix, such as `msm_mux_foo` for `MSM_PIN_FUNCTION(foo)`.

## Integration Points
Every MSM-style Qualcomm TLMM SoC file in this area includes this header and passes a populated `struct msm_pinctrl_soc_data` into `msm_pinctrl_probe()`. The header also exposes PM ops so platform drivers can opt into common suspend/resume behavior.

## Risks
Most fields are compact bitfields, including several 5-bit fields; sentinel values such as `-1` become all-ones bitfield values and are safe only when the core avoids those fields for non-GPIO groups. Function array order must match the numeric mux slot expected by hardware. Incorrect `.gpio_func` or `.egpio_func` values change common-core mux behavior across every group.

## Test and Build Signals
Build signals are broad: all SoC table files must compile against this header, designated initializers must match existing fields, and exported declarations must match `pinctrl-msm.c`. Runtime signals are indirect: successful SoC probe, correct mux/pinconf/GPIO/IRQ behavior, wake IRQ routing, and no out-of-range register access due to malformed group data.
