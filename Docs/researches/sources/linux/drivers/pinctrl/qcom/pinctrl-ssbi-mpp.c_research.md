# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ssbi-mpp.c

## Purpose
This file implements the legacy Qualcomm PM8xxx SSBI MPP driver. It maps PMIC multi-purpose pins into pinctrl groups, mux modes, pinconf settings, GPIO operations, and hierarchical IRQs.

## Important APIs/Data Structures
- `struct pm8xxx_pin_data` caches each MPP register address, mode (`digital`, `analog`, or `sink`), input/output/high-Z/paired state, output value, power source, DTEST, AMUX, analog output level, sink drive strength, and pull-up value.
- `struct pm8xxx_mpp` owns device state, parent regmap, registered pinctrl device, GPIO chip, pinctrl descriptor, and pin count.
- `pm8xxx_mpp_update()` is the central encoder from cached state into the single SSBI MPP control byte.
- `pm8xxx_mpp_bindings[]` provides custom pinconf properties: `qcom,amux-route`, `qcom,analog-level`, `qcom,dtest`, and `qcom,paired`.
- `pm8xxx_pinconf_ops`, `pm8xxx_pinmux_ops`, `pm8xxx_pinctrl_ops`, `pm8xxx_mpp_template`, and `pm8xxx_mpp_irq_chip` provide the kernel-facing operations.

## Control Flow
- `pm8xxx_mpp_probe()` allocates state, obtains the parent regmap, copies `pm8xxx_pinctrl_desc`, allocates pin descriptors and per-pin data, and reads each pin's initial single-byte register state.
- `pm8xxx_pin_populate()` decodes type, level, and control fields into digital input/output/bidirectional, analog input/output, sink, DTEST sink, or DTEST output cached state.
- Pinctrl exposes one group per MPP and three functions. `pm8xxx_pinmux_set_mux()` changes `pin->mode` and calls `pm8xxx_mpp_update()`.
- `pm8xxx_pin_config_set()` updates cached generic/custom pinconf values and calls `pm8xxx_mpp_update()` once after processing all configs.
- GPIO direction/get/set paths update the same cached state and re-encode the MPP register; input reads use IRQ line state.
- Probe attaches a hierarchical IRQ chip, choosing a special parent hwirq offset for `qcom,pm8821-mpp`, then registers GPIO and a pin range.

## Dependencies
- Uses Linux platform, OF, regmap, pinctrl, pinconf-generic, pinmux, gpiolib, interrupt, and debugfs/seq_file APIs.
- Uses `dt-bindings/pinctrl/qcom,pmic-mpp.h` for shared MPP binding constants.
- Uses `../core.h` and `../pinctrl-utils.h` for pinctrl utility integration.
- Requires a parent SSBI/PMIC regmap and parent IRQ domain.

## Integration Points
- Platform driver name is `qcom-ssbi-mpp`; OF compatibles include `qcom,pm8018-mpp`, `qcom,pm8038-mpp`, `qcom,pm8058-mpp`, `qcom,pm8821-mpp`, `qcom,pm8917-mpp`, and `qcom,pm8921-mpp`.
- External GPIO and IRQ numbers are one-based and translated with `PM8XXX_MPP_PHYSICAL_OFFSET`.
- Parent IRQ hwirq mapping uses offset `0x80`, except `pm8821` uses offset `24`.
- Pin consumers select `mpp1` through `mpp12` groups with `digital`, `analog`, or `sink` functions plus generic and custom MPP pinconf properties.

## Risks
- The checked source contains duplicated `return ARRAY_SIZE(pm8xxx_mpp_functions);` and duplicated `ctrl = (val) & 3;` statements, indicating local source duplication.
- `pm8xxx_mpp_direction_output()` receives `value` but does not assign it to `pin->output_value`; output direction may preserve an old level until a separate set call.
- Digital DTEST encoding differs between input, DTEST output, and sink modes, making off-by-one errors in `pin->dtest` particularly risky.
- `PIN_CONFIG_BIAS_HIGH_IMPEDANCE` sets `high_z = true` but there is no matching clear path except by changing related fields; state can persist across later configs.
- Input reads depend on an IRQ mapping and `irq_get_irqchip_state()` rather than a dedicated data register.

## Test/Build Signals
- Build signal: the SSBI MPP driver should compile with regmap, gpiolib, pinctrl, and IRQ support.
- Probe signal: supported PM8xxx MPP nodes should register one group per MPP and GPIO lines after each pin's register decodes successfully.
- Runtime signal: pinmux and pinconf changes should cause one SSBI register write per affected MPP through `pm8xxx_mpp_update()`.
- IRQ signal: child hwirqs should map to parent offsets `0x80` generally or `24` for PM8821.
- Failure signals include missing parent regmap, missing parent IRQ domain, failed register read/write, invalid mode encoding, invalid child IRQ specifier, and pin-range registration failure.
