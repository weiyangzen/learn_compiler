# Research: sources/linux/drivers/usb/common/ulpi.c

## Purpose
This file implements the ULPI PHY bus used by USB controllers that expose ULPI register access. It registers ULPI devices, matches ULPI PHY drivers by vendor/product or OF data, exports register read/write helpers, and exposes debugfs register dumps.

## Important APIs and Data Structures
Public APIs include `ulpi_read()`, `ulpi_write()`, `__ulpi_register_driver()`, `ulpi_unregister_driver()`, `ulpi_register_interface()`, and `ulpi_unregister_interface()`. Core data structures come from ULPI headers: `struct ulpi`, `struct ulpi_ops`, `struct ulpi_driver`, and `struct ulpi_device_id`. The local bus object is `ulpi_bus`, with device type and modalias attributes.

## Control Flow
Subsystem init creates a debugfs root and registers the ULPI bus. A controller calls `ulpi_register_interface()` with register-access ops; the code allocates a ULPI device, finds an optional OF child, verifies scratch-register access, reads vendor/product IDs, requests a matching module, registers the device, and creates a debugfs `regs` file. Driver registration attaches ULPI PHY drivers to the bus. Unregister paths remove debugfs entries and unregister devices or drivers.

## Dependencies
The file depends on ULPI interface/driver/register headers, device core bus APIs, module autoloading, OF and ACPI companion handling, clock default configuration, debugfs, seq_file, and controller-provided read/write operations.

## Integration Points
USB controller drivers instantiate ULPI interfaces; PHY drivers bind through this bus. OF nodes named `ulpi` under a controller or its parent can provide compatible-based matching and clock defaults. Debugfs integrates under the ULPI module root and exposes PHY register state.

## Risks
ULPI device registration depends on working low-level register ops; failed scratch access falls back to OF module requests and can still leave ID fields zero. Lifetime is split between device registration and manual allocation, so error paths must avoid leaked OF references or double frees. The debugfs register dump performs live register reads and may fail if the bus is unavailable.

## Test and Build Signals
Build signals include the `ulpi` module/object and exported symbols resolving for controller and PHY drivers. Runtime signals include modalias strings such as `ulpi:vVVVVpPPPP`, successful PHY driver probe, debugfs `regs` output, and module autoload from either ULPI IDs or OF compatible data.
