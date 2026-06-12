# Research: sources/linux/drivers/video/backlight/apple_bl.c

## Purpose
This x86 ACPI platform driver provides backlight control for Intel-based Apple systems by triggering firmware SMIs through chipset-specific I/O ports. It is used only when ACPI video backlight selection says a vendor driver should handle the backlight.

## Important APIs and Data Structures
`struct hw_data` describes the I/O region, backlight operations, and low-level brightness setter for a chipset family. Two implementations exist: Intel ports `0xb2/0xb3` and Nvidia ports `0x52e/0x52f`. Important functions are chipset-specific set/get/update helpers, `apple_bl_probe`, `apple_bl_remove`, and module init/exit.

## Control Flow
Init checks `acpi_video_get_backlight_type()` and registers the platform driver only for vendor backlight handling. Probe identifies the PCI host bridge vendor, selects Intel or Nvidia I/O operations, tests whether firmware responds by reading and temporarily setting brightness if needed, reserves the I/O ports, registers a `BACKLIGHT_PLATFORM` device with max brightness 15, reads initial brightness, and updates status. Remove unregisters the backlight and releases the I/O region.

## Dependencies
The driver depends on x86 ACPI, PCI host bridge discovery, raw I/O port access (`inb`/`outb`), ACPI video backlight policy, platform devices, and the backlight core.

## Integration Points
It matches ACPI ID `APP0002` and has alias `mbp_nvidia_bl`. It integrates with the backlight class and ACPI video arbitration so it does not bind when another preferred backlight provider, such as gmux, should be used.

## Risks
The implementation deliberately triggers opaque firmware SMIs. It may fail under EFI or on unknown host bridge vendors. The probe tests brightness by writing level 1 and then restoring 0 if the initial read is zero, which can visibly flash or change state. Raw I/O access requires correct region ownership.

## Test and Build Signals
Signals include build with `CONFIG_BACKLIGHT_APPLE`, ACPI backlight type selection, detection of Intel/Nvidia host bridge vendors, successful I/O region reservation, sysfs brightness 0-15 writes, and no registration when ACPI policy selects a non-vendor backlight.
