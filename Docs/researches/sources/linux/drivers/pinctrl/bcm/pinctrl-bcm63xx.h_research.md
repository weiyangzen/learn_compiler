# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm63xx.h

## Purpose
This header defines the shared contract between the BCM63xx common core and the SoC-specific pinctrl drivers. It provides common state, SoC descriptor structure, group helper macro, bank math, and the common probe prototype.

## Important APIs/Data Structures
`struct bcm63xx_pinctrl_soc` supplies common probe inputs: pinctrl ops, pinmux ops, pin descriptors, pin count, and GPIO count. `struct bcm63xx_pinctrl` is the common runtime object with device pointer, regmap, pinctrl descriptor/device, and opaque `driver_data`. `BCM_PIN_GROUP(n)` builds a `pingroup` from a `n##_pins` array. `bcm63xx_bank_pin()` returns a pin's line number within a 32-GPIO bank.

## Control Flow
The header does not implement driver control flow beyond the inline bank helper. SoC drivers construct static `bcm63xx_pinctrl_soc` instances and pass them, plus optional private data, to `bcm63xx_pinctrl_probe()`. Their callbacks later recover `struct bcm63xx_pinctrl` from `pinctrl_dev_get_drvdata()`.

## Dependencies
The header includes Linux pinctrl declarations and assumes regmap, platform-device, and pinmux/pinctrl operation types are available to the including C files. It is paired directly with `pinctrl-bcm63xx.c`.

## Integration Points
This is the integration surface for all BCM63xx SoC-specific files in this work item. It lets the common core remain generic while each SoC supplies hardware-specific mux tables and callbacks. The opaque `driver_data` field is used by SoCs such as BCM6358 and BCM6368 for regmap-field overlay state.

## Risks
Because the common state is shared across multiple SoC files, changes to the structure or probe signature can break every BCM63xx driver. `BCM63XX_BANK_GPIOS` and `bcm63xx_bank_pin()` encode the 32-line bank assumption; any SoC with a different bank width would need a broader contract. The `driver_data` pointer is untyped, so SoC callbacks must cast it consistently.

## Test/Build Signals
Build success of all BCM63xx SoC drivers is the primary signal for this header. Runtime validation comes indirectly from common probe success and correct bank-relative register programming in SoC-specific callbacks.
