# Research: sources/linux/drivers/platform/x86/x86-android-tablets/x86-android-tablets.h

## Purpose
This header defines the shared contract for the DMI-based x86 Android tablet quirk framework. It describes how board files declare missing devices, IRQ wiring, GPIO chip type, optional init/exit hooks, and exported board descriptors.

## Important APIs/Data Structures
Key types are `enum x86_acpi_irq_type`, `enum x86_gpiochip_type`, `struct x86_acpi_irq_data`, `struct x86_i2c_client_info`, `struct x86_spi_dev_info`, `struct x86_serdev_info`, and `struct x86_dev_info`. Helper declarations are `x86_android_tablet_get_gpiod()` and `x86_acpi_irq_helper_get()`. The header also declares Bay Trail and Cherryview GPIO chip software-node arrays and all board `x86_dev_info` objects used by the DMI table.

## Control Flow
Board files populate `x86_dev_info`; the core uses it to load modules, register software nodes, instantiate I2C/SPI/platform/serdev devices, create GPIO-button nodes, call `.init`, and later call `.exit`. IRQ helper data can describe APIC GSIs, GPIO interrupts, PMIC interrupts, or no IRQ.

## Dependencies
The header includes GPIO consumer APIs, I2C board-info types, IRQ domain bus tokens, and SPI board-info types. It forward-declares platform device and software-node types to reduce include pressure.

## Integration Points
`dmi.c` uses the extern board descriptors and DMI table declaration. Board files such as `lenovo.c` and `other.c` include this header to publish their descriptors. `core.c` implements the helper functions and consumes the common structures.

## Risks
This header is the cross-file ABI for the whole tablet quirk subsystem. Field-order or semantic changes affect every board file. IRQ descriptions encode ACPI polarity/trigger information and GPIO ownership details; mismatches can cause broken interrupts or leaked GPIO descriptors. The serdev union supports either ACPI or PCI controller identification, so users must set the correct member consistently.

## Test/Build Signals
Build with all x86-android-tablets board files enabled to catch declaration drift. Runtime tests should confirm each DMI match produces the expected devices, IRQ mappings, software nodes, and init/exit sequencing without leaking GPIOs or software-node references.
