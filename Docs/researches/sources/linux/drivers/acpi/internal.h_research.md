# Research: sources/linux/drivers/acpi/internal.h

## Purpose
This header is the internal contract for Linux ACPI core code. It collects cross-file prototypes, internal constants, conditional stubs, and the embedded-controller type definitions used throughout `drivers/acpi`.

## Important APIs/Data Structures
- Global subsystem entry points cover scan, PCI, processor, platform, sysfs, power-resource, thermal, hotplug, and debugfs initialization.
- The file defines `ACPI_STA_DEFAULT` and `struct acpi_device_bus_id` for ACPI device-node creation.
- The EC section is the most substantial local data definition here: `enum acpi_ec_event_state`, `struct acpi_ec`, `first_ec`, and the exported/internal EC helper prototypes.
- Many features are wrapped in config-specific inline stubs, for example PCI root/link support, dock support, debugfs, LPSS, and ACPI EC support.

## Control Flow
- This header does not execute code, but it determines how control can pass across ACPI core compilation units.
- Conditional stubs ensure callers can compile unchanged even when a feature such as ACPI EC, dock support, or debugfs is absent.

## Dependencies
- Linux ACPI core types, `idr.h`, and assorted subsystem-visible structures declared elsewhere in the kernel.
- Build-time config symbols drive which prototypes are live versus stubbed.

## Integration Points
- Any file under `drivers/acpi` that needs internal ACPI services includes this header.
- The EC definitions here are shared directly by `ec.c`, `ec_sys.c`, and any subsystem that consumes EC helpers.
- The extensive function list reflects the internal layering of the ACPI core without exposing these details to ordinary device drivers.

## Risks
- Because this header is broad, structural changes can ripple across many ACPI core files and silently change behavior through inline stubs.
- The `struct acpi_ec` definition is shared state for concurrency-heavy code; field ordering and semantics matter to several source files.
- Config-dependent stubs can hide missing functionality at link time, so runtime behavior may differ sharply between kernel configurations.

## Test/Build Signals
- The primary signal is compile-time consistency across all ACPI core units that include it.
- Config toggles such as `CONFIG_ACPI_EC`, `CONFIG_DEBUG_FS`, `CONFIG_PCI`, `CONFIG_X86`, and `CONFIG_ARM64` change which APIs are real and therefore what runtime coverage exists.
