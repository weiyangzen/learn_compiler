# Research: sources/linux/drivers/power/supply/gpio-charger.c

## Purpose
Implements a generic charger power supply for hardware that exposes charger online/status and optional charge-current-limit control through GPIOs.

## Important APIs/Data Structures
`struct gpio_charger` stores the device, IRQs, wakeup state, power supply and descriptor, online GPIO, charge-status GPIO, optional current-limit GPIO array, current-limit mapping table, and cached selected limit. `struct gpio_mapping` maps a current limit in microamps to packed GPIO output bits.

## Control Flow
Probe reads platform data or firmware data, obtains the optional online GPIO, optional charge-status GPIO, initializes optional current-limit GPIOs and sorted mapping table, builds a property list only for available features, registers the charger, requests IRQs on input GPIOs, stores drvdata, and initializes wakeup. Property reads return online GPIO state, charge-status-derived status, or cached current limit. Writes to constant charge current select the first mapping with limit less than or equal to the requested value, defaulting to the smallest limit for safety.

## Dependencies
Uses GPIO descriptors and arrays, device properties, optional legacy `gpio-charger` platform data, wakeup/IRQ APIs, OF compatible `gpio-charger`, and the power-supply core.

## Integration Points
Firmware can provide `charger-type`, `charge-current-limit-mapping`, and `charge-current-limit-default-microamp`. Platform data can provide name/type and supplied-to relationships.

## Risks
`gpio_charger_get_type()` warns with `chargetype` even when the string read failed, so the pointer may be uninitialized in that diagnostic path. Suspend only enables wake for `gpio_charger->irq`, not the charge-status IRQ. Current-limit mapping must be sorted descending, and invalid firmware data fails probe.

## Test/Build Signals
Build uses `module_platform_driver()`, `MODULE_DEVICE_TABLE(of, ...)`, and `MODULE_ALIAS("platform:gpio-charger")`. Runtime checks include dynamic properties for present GPIOs, IRQ-triggered uevents, writable current limit selection, default limit setup, and suspend/resume wake behavior.
