# Research: sources/linux/include/linux/eisa.h

## Purpose
Defines the EISA bus device/driver model interface, resource constants, root bus registration data, and helpers for driver-private data.

## Important APIs/Data Structures
Constants cover slot/resource limits and EISA controller offsets. `struct eisa_device` stores ID, slot, state, base address, resources, DMA mask, embedded `struct device`, and optional pretty name. `struct eisa_driver` wraps an ID table and `device_driver`. `struct eisa_root_device` describes a bridge/root bus. APIs include `eisa_driver_register()`, `eisa_driver_unregister()`, `eisa_root_register()`, `eisa_get_drvdata()`, and `eisa_set_drvdata()`.

## Control Flow
Root registration discovers/probes slots, creates `eisa_device` objects, and matches drivers through `eisa_device_id`. Drivers register with the EISA bus type when `CONFIG_EISA` is enabled; otherwise stubs allow source to build.

## Dependencies
Includes `linux/ioport.h`, `linux/device.h`, and `linux/mod_devicetable.h`.

## Integration Points
Integrates legacy EISA hardware with the Linux driver core and resource management. `EISA_bus` provides a global availability signal.

## Risks
EISA resource indexing and base address math are hardware-specific. Stubbed registration returns success when EISA is disabled, so users must not assume hardware exists merely because registration succeeded.

## Test/Build Signals
Signals include `CONFIG_EISA` and !`CONFIG_EISA` builds, bus enumeration on legacy systems/emulators, correct device ID matching, and resource assignment for up to eight slots.
