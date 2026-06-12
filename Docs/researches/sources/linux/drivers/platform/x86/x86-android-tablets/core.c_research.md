# Research: sources/linux/drivers/platform/x86/x86-android-tablets/core.c

## Purpose
Implements the runtime engine for x86 Android tablet DSDT fixups. It selects a DMI-matched board descriptor and instantiates missing I2C, SPI, serdev, platform, GPIO-key, GPIO-chip software-node, and board software-node resources.

## Important APIs/Data Structures
Important functions include `x86_android_tablet_get_gpiod()`, `x86_acpi_irq_helper_get()`, I2C/SPI/serdev instantiation helpers, `x86_android_tablet_probe()`, and `x86_android_tablet_remove()`. Global arrays track instantiated clients/devices for reverse-order cleanup. It exports Bay Trail and Cherry View GPIO chip software nodes for board files.

## Control Flow
`module_init` creates a platform bundle whose probe performs DMI matching. Probe preloads required modules, registers GPIO-chip and board software-node groups, runs optional board init, allocates tracking arrays, instantiates I2C clients, SPI devices, platform devices, serdev devices, and optional gpio-keys devices. On any error or remove, resources are torn down in reverse order and optional board exit runs.

## Dependencies
Depends on DMI data from `dmi.c`, ACPI, GPIO lookup and descriptor APIs, I2C, SPI, PCI parent matching, serdev helpers, platform device APIs, software nodes, module loading, and IRQ domain helpers.

## Integration Points
Board files provide `struct x86_dev_info` descriptors consumed by this file. The driver bridges firmware defects to normal subsystem devices, allowing standard peripheral drivers to bind.

## Risks
Global state means only one matched tablet instance is expected. Dynamic GPIO lookup before consumer creation is explicitly special-case and must not be generalized. Error unwinding must match partial initialization state. APIC/GPIO/PMIC IRQ helpers manipulate low-level IRQ mappings and can conflict with stale ACPI-enumerated resources.

## Test/Build Signals
Build requires all referenced board descriptors and subsystem helpers. Runtime signals include successful DMI match, module requests, software-node registration, device creation on expected buses, correct reverse cleanup on failure/unload, and absence of GPIO/IRQ lookup errors.
