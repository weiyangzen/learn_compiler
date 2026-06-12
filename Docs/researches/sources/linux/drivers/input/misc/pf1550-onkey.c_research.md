# Research: sources/linux/drivers/input/misc/pf1550-onkey.c

## Purpose
This file implements the PF1550 PMIC ONKEY input driver. It reports PF1550 ONKEY interrupt classes as `KEY_POWER` press/release events and optionally configures wakeup and PMIC reset behavior.

## Important APIs/Data Structures
`struct onkey_drv_data` stores the device pointer, parent PF1550 data, wakeup flag, and input device. The driver handles six IRQ indices: push interrupt as release and 1s/2s/3s/4s/8s long-press interrupts as pressed state. It uses PF1550 regmap bits including `PF1550_ONKEY_RST_EN` and ONKEY interrupt masks.

## Control Flow
`pf1550_onkey_probe()` allocates state, gets parent PF1550 data/regmap, reads parent `wakeup-source`, optionally clears `PF1550_ONKEY_RST_EN` when `nxp,disable-key-power` is present, allocates input, enables `KEY_POWER` unless disabled, stores driver data, requests all six threaded IRQs with `IRQF_NO_SUSPEND`, registers input, and enables device wakeup. The IRQ handler maps the fired Linux IRQ back to a platform IRQ index and reports state based on the index.

Suspend masks ONKEY interrupts when not wake-capable, or enables IRQ wake for all present IRQs when wake-capable. Resume reverses that behavior by unmasking or disabling IRQ wake.

## Dependencies
The driver depends on the PF1550 MFD/regmap definitions, platform IRQ resources, threaded IRQs, input core, firmware properties, and PM sleep helpers. It registers platform ID `pf1550-onkey`.

## Integration Points
The PF1550 parent supplies regmap and six IRQ resources. Parent firmware properties control wakeup and whether key-power reset remains enabled. User space receives a BUS_HOST input device named after the platform device.

## Risks
The IRQ handler calls `platform_get_irq()` in a loop for every interrupt, so IRQ-resource lookup failures during runtime could affect classification. If `nxp,disable-key-power` is set, the input device may register without `KEY_POWER` capability while IRQs still report it. Suspend writes masks but does not check regmap write errors.

## Test/Build Signals
Build hooks are `MODULE_DEVICE_TABLE(platform, pf1550_onkey_id)` and `module_platform_driver(pf1550_onkey_driver)`. Testing should cover all six IRQ classes, key-power disabled mode, wake and non-wake suspend paths, IRQ wake enable/disable, interrupt mask writes, and missing IRQ resources.
