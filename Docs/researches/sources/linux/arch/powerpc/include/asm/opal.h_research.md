# Research: sources/linux/arch/powerpc/include/asm/opal.h

## Purpose
Defines the high-level in-kernel OPAL interface: exported firmware call prototypes, console/logging helpers, notifier hooks, async completion helpers, and shared constants for PowerNV systems.

## Important APIs/data structures
- `opal_kobj` and `opal_node` expose firmware presence in sysfs and the device tree.
- The header declares a large set of `opal_*` call prototypes for console, RTC, NVRAM, PCI/PHB control, interrupts, flash, sensors, XIVE, NPU, IPMI, and more.
- `struct opal_i2c_request`, `struct opal_sg_list`, and notifier registration APIs support subsystem-specific payloads and notifications.
- `opal_get_async_rc()` extracts completion results from an OPAL async token buffer.

## Control flow
Subsystems issue synchronous or asynchronous firmware calls through these prototypes, poll/retry around `OPAL_BUSY` style returns, and optionally register notifiers for inbound OPAL messages.

## Dependencies
Includes `asm/opal-api.h` and `linux/notifier.h`, and expects the OPAL firmware ABI structures and enums declared there.

## Integration points
This is the primary software-facing header for PowerNV firmware interaction across console, PCI, interrupt, error log, flash, and service-processor subsystems.

## Risks
The surface area is large and firmware-specific. Callers must match buffer ownership, endianness, and async semantics precisely or firmware interactions will fail in non-obvious ways.

## Test/build signals
Signals include PowerNV builds, subsystem compilation against the prototypes, and runtime OPAL call coverage across console, PCI, and event/log paths.
