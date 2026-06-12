# Research: sources/linux/drivers/acpi/x86/lpss.c

## Purpose
This file implements x86 ACPI support for Intel LPSS devices. It recognizes ACPI IDs for LPSS peripherals, maps their private MMIO registers, applies per-device quirks and setup, registers clocks, creates platform devices, wires device links, and supplies a custom PM domain for suspend/runtime PM behavior.

## Important APIs/Data Structures
- `struct lpss_device_desc` describes a device family: flags, clock connection name, private register offset/size, optional properties, setup callback, and `resume_from_noirq`.
- `struct lpss_private_data` stores the ACPI companion, MMIO base/size, registered clock, descriptor, and saved private register context.
- `acpi_lpss_device_ids[]` maps many ACPI HIDs to `lpss_device_desc` instances.
- `acpi_lpss_create_device()` is the main attach path.
- `acpi_lpss_pm_domain` defines activate/dismiss and sleep/runtime PM callbacks.
- `acpi_lpss_platform_notify()` and `acpi_lpss_bind()` add PM domain/sysfs/LTR integration when a driver or device appears.

## Control Flow
`acpi_lpss_init()` initializes LPSS clocks, enables a Bay Trail/Airmont quirk when matched, registers a platform-bus notifier, and adds the ACPI scan handler. When a matching ACPI node is attached, `acpi_lpss_create_device()` allocates `lpss_private_data`, gets memory resources, ioremaps the private register window, runs any setup callback, registers clocks if requested, fixes up ACPI power state assumptions, stores driver data, and finally calls `acpi_create_platform_device()`.

After device creation, `acpi_lpss_create_device_links()` optionally builds selected consumer/supplier links based on a curated `_DEP` translation table rather than blindly mirroring firmware dependencies. At bind/add time, notifier logic attaches `acpi_lpss_pm_domain`, optionally creates the `lpss_ltr` sysfs group, and enables per-device latency tolerance updates.

PM handling is the other major flow:
- save/restore private register context for selected devices,
- enforce D3-to-D0 delays unless quirked off,
- manage LPSS island power through IOSF/PMC on affected Atom systems,
- split suspend/resume between late/noirq/early phases depending on `resume_from_noirq`.

## Dependencies
- ACPI scan, power, and platform-device helpers.
- x86 CPU matching, DMI, PMC Atom, and IOSF MBI interfaces.
- Common clock framework and LPSS clock provider support.
- Generic PM domain and runtime PM infrastructure.
- PWM, PXA SSP, and property APIs for specific child devices.

## Integration Points
- Platform drivers for LPSS UART/I2C/SPI/PWM/SDIO devices consume the platform devices and properties created here.
- The PM core uses `acpi_lpss_pm_domain` callbacks for system and runtime power transitions.
- Device power-latency QoS can drive LTR register updates through `dev->power.set_latency_tolerance`.
- Device links coordinate LPSS suppliers such as PMIC I2C controllers with consumers like graphics or SD controllers.

## Risks
- The file is highly configuration- and platform-specific; wrong descriptor flags can break probing, clocks, or suspend/resume.
- MMIO window sizing is critical because LTR and context register accesses use fixed offsets.
- The IOSF/PMC path changes island-wide power behavior and depends on platform quirk detection.
- Device-link creation intentionally ignores most raw `_DEP` edges; missing a needed curated link can produce ordering bugs.

## Test/Build Signals
- `CONFIG_X86_INTEL_LPSS` selects the full implementation; otherwise only ID registration remains.
- `CONFIG_PCI` is needed upstream in the build system to include this object.
- Runtime signals include successful platform-device creation, clock registration, `lpss_ltr` sysfs presence for LTR-capable devices, and stable suspend/runtime PM on Bay Trail/Braswell/Lynxpoint-class hardware.
