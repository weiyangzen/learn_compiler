# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-spmi-mpp.c

## Purpose
This file implements the Qualcomm SPMI PMIC MPP driver. It exposes PMIC multi-purpose pins as pinctrl groups, pinmux functions, pinconf-configurable electrical modes, GPIO lines, and hierarchical IRQ sources.

## Important APIs/Data Structures
- `struct pmic_mpp_pad` caches each MPP peripheral's SPMI base address, enable state, direction, paired/DTEST state, pull support, power source, analog mux route, analog output level, drive strength, and current function.
- `struct pmic_mpp_state` stores the device, parent regmap, pinctrl device, and GPIO chip.
- `pmic_mpp_bindings[]` defines custom pinconf properties: `qcom,amux-route`, `qcom,analog-level`, `qcom,dtest`, and `qcom,paired`.
- `pmic_mpp_functions[]` exposes the three high-level MPP functions: `digital`, `analog`, and `sink`.
- `pmic_mpp_pinctrl_ops`, `pmic_mpp_pinmux_ops`, `pmic_mpp_pinconf_ops`, `pmic_mpp_gpio_template`, and `pmic_mpp_irq_chip` wire the driver into pinctrl, gpiolib, and IRQ domains.

## Control Flow
- `pmic_mpp_probe()` reads the base `reg`, derives `npins` from OF match data, checks it fits `pmic_mpp_groups[]`, and allocates pin descriptors plus per-pin pads.
- `pmic_mpp_populate()` validates each peripheral type/subtype, determines source count and pull support, reads mode/function selector, VIN, pull, analog-input, sink, analog-output, and enable registers, then fills `pmic_mpp_pad`.
- `pmic_mpp_write_mode_ctl()` converts cached function, input/output flags, DTEST selector, paired mode, and output level into `PMIC_MPP_REG_MODE_CTL`.
- `pmic_mpp_set_mux()` changes the cached function, writes mode control, and writes master enable.
- `pmic_mpp_config_set()` updates cached pinconf fields and writes VIN, pull when supported, analog input, analog output, mode control, sink strength, and enable registers.
- Probe registers pinctrl first, discovers the parent IRQ domain, initializes a hierarchical `gpio_irq_chip`, adds the GPIO chip, and adds a pin range.

## Dependencies
- Uses Linux platform, OF, regmap, pinctrl, pinconf-generic, pinmux, gpiolib, IRQ-domain, and seq_file/debug support.
- Uses `dt-bindings/pinctrl/qcom,pmic-mpp.h` for public MPP pinconf values such as AMUX routes.
- Uses shared pinctrl utility helpers from `../core.h` and `../pinctrl-utils.h`.
- Requires a parent PMIC regmap and an OF interrupt parent domain.

## Integration Points
- Platform driver name is `qcom-spmi-mpp`; OF compatibles include `qcom,pm8019-mpp`, `qcom,pm8226-mpp`, `qcom,pm8916-mpp`, `qcom,pm8941-mpp`, `qcom,pm8994-mpp`, and related PMI/PMA variants.
- External GPIO/IRQ specifiers are one-based and translated with `PMIC_MPP_PHYSICAL_OFFSET`.
- Parent IRQ mapping adds `0xc0` to child hwirq and uses `gpiochip_populate_parent_fwspec_fourcell`.
- Pin consumers use `mpp1` through `mpp8` groups and `digital`, `analog`, or `sink` functions plus generic and Qualcomm custom pinconf properties.

## Risks
- The file contains duplicated local declarations such as `unsigned int val;` in `pmic_mpp_write_mode_ctl()` and a duplicated `if (flags)` line in `pmic_mpp_of_xlate()`, which are build-risk signals in the checked source.
- `pmic_mpp_populate()` assigns `pad->dtest = sel + 1` for selector values at or above `PMIC_MPP_SELECTOR_DTEST_FIRST`; because write side encodes `DTEST_FIRST + dtest - 1`, this path is sensitive to off-by-one mistakes.
- Pull-up configuration is only meaningful for subtypes with `has_pullup`; callers can request bias on unsupported pins and see no pull register write.
- `PIN_CONFIG_DRIVE_STRENGTH` writes raw sink strength without local range checking.
- IRQ parent offset is fixed at `0xc0`; a PMIC variant with different MPP interrupt numbering would need a separate mapping.

## Test/Build Signals
- Build signal: enabling the SPMI MPP driver should compile this file with pinctrl, gpiolib, regmap, and IRQ-domain support.
- Probe signal: supported MPP nodes should populate all pins, register pinctrl and GPIO, and attach a hierarchical IRQ domain.
- Functional signal: pinconf changes should be visible in PMIC registers for VIN, pull, AMUX, AOUT, sink, mode, and enable controls.
- IRQ signal: requesting interrupts on one-based MPP specifiers should translate to zero-based child hwirqs and parent hwirqs offset by `0xc0`.
- Failure signals include unknown MPP subtype, missing `reg`, missing IRQ parent domain, invalid AMUX route, invalid pull-up resistance, and pin-range registration failure.
