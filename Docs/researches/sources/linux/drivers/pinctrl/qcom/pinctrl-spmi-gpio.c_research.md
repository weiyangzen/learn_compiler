# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-spmi-gpio.c

## Purpose
This file implements the Qualcomm SPMI PMIC GPIO pinctrl, pinmux, pinconf, GPIO, and IRQ-domain driver. It supports many PMIC compatibles by using the device-tree match data as the number of GPIO peripherals and by discovering each pin's subtype and current register state at probe time.

## Important APIs/Data Structures
- `struct pmic_gpio_pad` caches per-pin SPMI base address, enable state, direction, LV/MV subtype support, power source count, pull, buffer type, drive strength, mux function, ATEST, and DTEST buffer.
- `struct pmic_gpio_state` owns the parent regmap, registered `pinctrl_dev`, `gpio_chip`, USID, and PID base used for parent interrupt mapping.
- `pmic_gpio_bindings[]` exposes Qualcomm custom pinconf properties: `qcom,pull-up-strength`, `qcom,drive-strength`, `qcom,atest`, `qcom,analog-pass`, and `qcom,dtest-buffer`.
- `pmic_gpio_pinctrl_ops`, `pmic_gpio_pinmux_ops`, `pmic_gpio_pinconf_ops`, and `pmic_gpio_gpio_template` connect the cached state to the kernel pinctrl and gpiolib APIs.
- `spmi_gpio_irq_chip` and the `gpio_irq_chip` setup in probe provide hierarchical IRQ support over the parent SPMI interrupt domain.

## Control Flow
- `pmic_gpio_probe()` reads the node `reg`, gets `npins` from OF match data, allocates descriptors and per-pin pads, and obtains the parent device regmap.
- For each pin, `pmic_gpio_populate()` validates the PMIC GPIO type/subtype, derives source count and LV/MV behavior, reads mode, pull, VIN, DTEST, output, and ATEST registers, and seeds `pmic_gpio_pad`.
- Probe registers a dynamic pinctrl descriptor, configures a hierarchical `gpio_irq_chip`, adds the `gpio_chip`, and adds a pin range when old device trees lack `gpio-ranges`.
- Pinmux changes pass through `pmic_gpio_set_mux()`, which maps function slots differently for LV/MV and non-LV/MV subtypes before programming mode/source registers and master enable.
- Pin configuration changes pass through `pmic_gpio_config_set()`, update the cached pad state, then write VIN, pull, output buffer, DTEST, mode, LV/MV-specific analog/output-source registers, and enable control in order.
- GPIO direction/get/set operations are thin wrappers around pinconf updates or real-time status reads.

## Dependencies
- Uses Linux pinctrl, pinconf-generic, pinmux, gpiolib, hierarchical IRQ, OF, platform-device, SPMI, and regmap APIs.
- Uses `dt-bindings/pinctrl/qcom,pmic-gpio.h` constants for public function names, pulls, and strength values.
- Includes `../core.h` and `../pinctrl-utils.h` for pinctrl integration helpers and DT map freeing.
- Requires the parent SPMI device to expose a regmap and an OF interrupt parent domain.

## Integration Points
- Platform driver name is `qcom-spmi-gpio`; OF compatibles include many PMIC GPIO blocks such as `qcom,pm8941-gpio`, `qcom,pm8998-gpio`, `qcom,pm8550-gpio`, and newer PMH/PMI/PMK/PMX variants.
- Device-tree GPIO specifiers are one-based externally and translated by subtracting `PMIC_GPIO_PHYSICAL_OFFSET`.
- IRQ allocation uses four-cell parent fwspecs containing USID, parent hwirq, an unused zero cell, and interrupt type.
- Pin consumers integrate through group names `gpio1` through `gpio36`, mux functions from `pmic_gpio_functions[]`, generic pinconf properties, and the Qualcomm custom properties.

## Risks
- The function array contains a duplicated `PMIC_GPIO_FUNC_INDEX_FUNC3` initializer; if compiled as shown, this is a table-maintenance red flag and may produce override diagnostics depending on compiler settings.
- Non-LV/MV and LV/MV GPIO subtypes use different register encodings; incorrect function remapping or ATEST/DTEST handling can program invalid hardware state.
- `pmic_gpio_populate()` sets `pad->num_sources = 8` twice for 8-channel subtypes, suggesting local source duplication in the file.
- IRQ parent hwirq mapping depends on `state->pid_base = reg >> 8`; a bad `reg` value in DT misroutes interrupts.
- The driver sets `can_sleep = false` while accessing a regmap backed by PMIC bus operations; correctness relies on the parent regmap being safe in these contexts.

## Test/Build Signals
- Build signal: this file should compile when the Qualcomm SPMI PMIC pinctrl Kconfig path is enabled with SPMI, gpiolib, pinctrl, and IRQ-domain support.
- Probe signal: a supported PMIC GPIO node with a valid parent regmap and interrupt parent should register a pinctrl device plus `ngpio` GPIO lines.
- Runtime signal: debugfs pin output should reflect enabled state, direction, level, function, VIN, bias, buffer, strength, ATEST, and DTEST.
- IRQ signal: GPIO IRQ requests should allocate through the child domain and call parent IRQ mask/unmask/type/wake operations.
- Failure signals include `incorrect block type`, `unknown GPIO type`, missing `reg`, missing parent IRQ domain, invalid power-source arguments, or pin-range registration errors.
