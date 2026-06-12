# Research: sources/linux/drivers/leds/leds-ss4200.c

## Purpose
This module drives LEDs on Intel SS4200-E and compatible NAS systems by programming ICH7 LPC GPIO registers. It also exposes a custom blink sysfs attribute per LED.

## Important APIs/Data Structures
`struct nasgpio_led` maps LED names to ICH7 GPIO bits and embeds `led_classdev`. Static arrays define ten HDD/power LEDs. The driver uses DMI whitelist entries, a PCI driver for ICH7 LPC discovery, raw I/O port access (`inl`/`outl`), and a spinlock protecting GPIO register access.

## Control Flow
`nas_gpio_init()` checks the DMI whitelist unless `nodetect` is set, registers the PCI driver, registers all LED class devices, and changes the power LED to solid amber. `ich7_lpc_probe()` enables the PCI device, reads PMBASE/GPIO base/control registers, claims the GPIO I/O region, and calls `ich7_gpio_init()` to configure GPIO use and direction. LED brightness writes update `GP_LVL` and clear blink on off. Blink writes update `GPO_BLINK`, accepting only default or 500/500 LED-core blink timing.

## Dependencies
The module depends on DMI, PCI, I/O port access, LED class, and x86 ICH7 LPC register definitions. Hardware detection is DMI-based with a module parameter override.

## Integration Points
The LED class exposes fixed LED names such as `hdd1:blue:sata`. The PCI driver provides the parent device for registration and the I/O base for all LED operations. A custom `blink` attribute is added through LED class groups.

## Risks
Raw I/O register manipulation is platform-specific and can affect unrelated GPIO users if detection is wrong. `nodetect` bypasses DMI protection. The PCI probe returns `-1` in one error path instead of a standard errno. The LED registration assumes `nas_gpio_pci_dev` was set by successful PCI probe. Brightness is binary despite comments noting unsupported hardware brightness control.

## Test/Build Signals
Build signals include PCI, DMI, and LED class availability. Runtime validation should check DMI matching, PCI GPIO region reservation, all ten LEDs registered, blink sysfs behavior, and cleanup on partial LED registration failure.
