# Research: sources/linux/include/linux/apple-gmux.h

## Purpose
This header defines detection helpers and register constants for Apple gmux, the microcontroller used in dual-GPU Mac systems for display switching, backlight, DDC, interrupts, and discrete GPU power control.

## Important APIs and Data Structures
Register macros describe PIO/indexed/MMIO gmux ports including version, display switch, DDC switch, external display switch, discrete power, brightness, and MMIO command ports. `enum apple_gmux_type` distinguishes PIO, indexed I/O, and MMIO devices. When `CONFIG_APPLE_GMUX` is enabled, inline helpers include `apple_gmux_is_indexed()`, `apple_gmux_is_mmio()`, `apple_gmux_detect()`, and `apple_gmux_present()`. Disabled builds return false.

## Control Flow
`apple_gmux_detect()` either uses a supplied PNP device or finds the first ACPI device matching `APP000B`, obtains its physical node, checks I/O resources first, and falls back to memory resources. It reads version bytes, probes indexed I/O when version bytes are all `0xff`, probes MMIO by mapping one byte around the command register, writes the detected type through `type_ret`, and drops the device reference before returning.

## Dependencies
The header includes `linux/acpi.h`, `linux/io.h`, and `linux/pnp.h`. It uses port I/O (`inb`, `outb`), MMIO mapping (`ioremap`, `ioread8`, `iounmap`), PNP resources, ACPI device lookup, and device reference counting.

## Integration Points
Graphics, backlight, runtime PM, and platform quirk code use `apple_gmux_present()` for coarse ACPI presence and `apple_gmux_detect()` for real hardware probing. The constants are consumed by the gmux driver when manipulating display routing and brightness.

## Risks
The helpers actively poke I/O ports during detection, so they must only be used on candidate gmux devices. The disabled-config `apple_gmux_detect()` stub has a different second-argument type (`bool *`) from the enabled form (`enum apple_gmux_type *`), which can expose compile-time issues depending on call-site guards. Resource-size checks are essential because register offsets assume at least `GMUX_MIN_IO_LEN` bytes.

## Test and Build Signals
Build signals include configurations with and without `CONFIG_APPLE_GMUX`. Runtime signals include detecting real dual-GPU Mac hardware, avoiding false positives from ACPI-only presence, identifying PIO/indexed/MMIO variants, and cleanly handling systems without gmux.
