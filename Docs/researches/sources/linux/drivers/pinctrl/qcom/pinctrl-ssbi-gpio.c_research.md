# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ssbi-gpio.c

## Purpose
This file implements the legacy Qualcomm PM8xxx SSBI GPIO pinctrl driver. It exposes PMIC GPIOs as pinctrl groups, mux functions, configurable pin states, GPIO lines, and hierarchical IRQ children of the parent SSBI/PMIC interrupt controller.

## Important APIs/Data Structures
- `struct pm8xxx_pin_data` caches each GPIO's SSBI register address, selected power source, mode, open-drain state, output value, bias, pull-up strength, output strength, disable state, mux function, and inversion.
- `struct pm8xxx_gpio` owns device state, parent regmap, pinctrl device, GPIO chip, pinctrl descriptor, and pin count.
- `pm8xxx_read_bank()` and `pm8xxx_write_bank()` implement the PM8xxx banked register protocol by selecting a bank in the high nibble and setting `PM8XXX_BANK_WRITE` for writes.
- `pm8xxx_gpio_bindings[]` provides Qualcomm custom properties `qcom,drive-strength` and `qcom,pull-up-strength`.
- `pm8xxx_pinconf_ops`, `pm8xxx_pinmux_ops`, `pm8xxx_pinctrl_ops`, `pm8xxx_gpio_template`, and `pm8xxx_irq_chip` define the kernel-facing operations.

## Control Flow
- `pm8xxx_gpio_probe()` allocates controller state, obtains the parent regmap, copies the static `pm8xxx_pinctrl_desc`, allocates pin descriptors and per-pin state, and populates each pin from SSBI banks 0 through 5.
- `pm8xxx_pin_populate()` reads banked power source, direction/output/open-drain, bias, strength/disable, function, and inversion into `pm8xxx_pin_data`.
- Pinctrl group and function callbacks expose one group per physical GPIO and all mux functions for each group.
- `pm8xxx_pinmux_set_mux()` caches the selected function and writes bank 4.
- `pm8xxx_pin_config_set()` updates cached pinconf fields, accumulates a bitmask of affected banks, and writes only those bank registers.
- Probe registers pinctrl, configures a hierarchical `gpio_irq_chip`, adds the GPIO chip, and adds a compatibility pin range when `gpio-ranges` is absent.

## Dependencies
- Uses Linux platform, OF, regmap, pinctrl, pinconf-generic, pinmux, gpiolib, interrupt, and seq_file APIs.
- Uses `dt-bindings/pinctrl/qcom,pmic-gpio.h` for shared PMIC GPIO function and strength constants.
- Uses `../core.h` and `../pinctrl-utils.h` for pinctrl utility integration.
- Requires a parent regmap and parent IRQ domain from the SSBI/PMIC parent device.

## Integration Points
- Platform driver name is `qcom-ssbi-gpio`; OF compatibles include `qcom,pm8018-gpio`, `qcom,pm8038-gpio`, `qcom,pm8058-gpio`, `qcom,pm8917-gpio`, and `qcom,pm8921-gpio`.
- External GPIO and IRQ specifiers are one-based and translated with `PM8XXX_GPIO_PHYSICAL_OFFSET`.
- Parent IRQ hwirqs are computed as child hwirq plus `0xc0` and parent fwspecs use the two-cell gpiolib helper.
- Pin consumers select `gpio1` through `gpio44` groups and functions such as normal, paired, func1, func2, and dtest routes.

## Risks
- The checked source contains duplicated `arg = 1;` in `pm8xxx_pin_config_get()`, which is harmless behaviorally but is a maintenance/build-warning signal.
- Several write helpers ignore return values in GPIO direction and pinmux paths, so regmap write failures may be hidden from callers.
- The `banks & BIT(4)` and `banks & BIT(5)` write paths in `pm8xxx_pin_config_set()` are present but no switch case sets those bits, making function and inversion writes unreachable through pinconf.
- `pm8xxx_gpio_get()` reads input level through the IRQ line state rather than a GPIO data register, so it depends on valid IRQ mapping.
- The strength enum accepts `PMIC_GPIO_STRENGTH_LOW` as an upper bound while debug output orders strength strings as no/high/medium/low, so callers must use binding values carefully.

## Test/Build Signals
- Build signal: the SSBI GPIO driver should compile with regmap, gpiolib, pinctrl, and IRQ support.
- Probe signal: supported PM8xxx GPIO nodes should register `npins` one-pin groups and GPIO lines after successfully reading all banked registers.
- Runtime signal: pinconf operations should produce bank writes only for affected mode, output, bias, strength, and disable fields.
- IRQ signal: child GPIO IRQ requests should translate one-based GPIO specifiers to parent hwirqs at offset `0xc0`.
- Failure signals include missing parent regmap, missing interrupt parent domain, failed bank read/write, invalid pull-up strength, invalid drive strength, or pin-range registration failure.
