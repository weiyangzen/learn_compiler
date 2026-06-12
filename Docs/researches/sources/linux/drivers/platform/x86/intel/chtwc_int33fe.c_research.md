# Research: sources/linux/drivers/platform/x86/intel/chtwc_int33fe.c

## Purpose
This pseudo-device driver handles Cherry Trail Whiskey Cove `INT33FE` ACPI devices found on selected GPD systems. It instantiates I2C clients for a MAX17047 fuel gauge, FUSB302 Type-C controller, and PI3USB30532 USB switch while adding missing software-node properties.

## Important APIs/Data Structures
`struct cht_int33fe_data` tracks the created I2C clients and DisplayPort fwnode link. Static software nodes describe MAX17047 supply linkage, FUSB302 Type-C connector properties, DisplayPort altmode, PI3USB30532 orientation/mode switch references, and USB role-switch linkage.

## Control Flow
Probe first DMI-gates the driver, waits for the expected bq24292i VBUS regulator, obtains the FUSB302 GPIO IRQ, registers software nodes, attaches the DisplayPort node as a secondary fwnode to GPU child `DD04`, and then creates or reprobes the MAX17047, FUSB302, and PI3USB30532 I2C devices from ACPI resource indexes. Failure paths unregister clients and software nodes in reverse order. Remove unregisters all child clients and removes fwnode links.

## Dependencies
The file depends on ACPI I2C resource enumeration, DMI, PCI GPU lookup, software-node infrastructure, regulator consumers, Type-C/USB PD property conventions, and existing bq24292i/xHCI role-switch/mux drivers.

## Integration Points
It bridges incomplete ACPI firmware to standard kernel drivers: `max17047`, `typec_fusb302`, and `pi3usb30532`. The software-node graph integrates Type-C connector, USB role-switch, orientation switch, mode switch, and DisplayPort altmode.

## Risks
Probe ordering is delicate: FUSB302 must not bind before regulator mappings and role-switch references exist. The code mutates a global software-node reference array before registration. DMI matching is intentionally narrow but based on unusual generic board strings. Reprobing an existing MAX17047 depends on secondary fwnode behavior.

## Test/Build Signals
Build is controlled by `CONFIG_INTEL_CHTWC_INT33FE`. Runtime signals include successful DMI match, no `-EPROBE_DEFER` once regulator and role-switch exist, child I2C devices binding, and a functional Type-C connector with fuel-gauge properties.
