# Research: sources/linux/drivers/gpu/drm/gma500/opregion.c

## Purpose
Implements ACPI OpRegion discovery and minimal ASLE/ACPI mailbox handling for GMA500. It maps the firmware graphics OpRegion, marks driver readiness, handles backlight ASLE requests, and registers an ACPI notifier.

## Important APIs/Data Structures
Public APIs are `psb_intel_opregion_setup()`, `psb_intel_opregion_init()`, `psb_intel_opregion_fini()`, `psb_intel_opregion_enable_asle()`, and `psb_intel_opregion_asle_intr()`. Internal packed structures model OpRegion header, ACPI, SWSCI, and ASLE mailboxes.

## Control Flow
Setup reads PCI ASLS, maps 8 KiB with `acpi_os_ioremap()`, validates `IntelGraphicsMem`, records mailbox pointers, and initializes ASLE work. Init marks ACPI `drdy` and registers a notifier. ASLE interrupt schedules work, which reads request bits and currently services backlight by translating 0-255 firmware brightness to `PSB_MAX_BRIGHTNESS`. Fini clears readiness, unregisters, cancels work, unmaps, and clears pointers.

## Dependencies
Depends on ACPI support, PCI config access, DRM logging, GMA backlight support, and pipe-stat IRQ helpers.

## Integration Points
Setup is called in the main driver load before chip setup. PSB/Oaktrail chip setup may call init after BIOS parsing decisions. IRQ code can call `psb_intel_opregion_asle_intr()`.

## Risks
Global `system_opregion` supports only one active device. Duplicate macro definitions increase maintenance risk. Only backlight ASLE is implemented; ALS, panel fitting, and PWM frequency requests are reported only through status bits when requested.

## Test/Build Signals
Signals include successful OpRegion signature detection, ACPI `drdy` set/cleared, ASLE pipe-stat enablement, and firmware backlight requests updating the DRM backlight.
