# Research: sources/linux/include/linux/ulpi/interface.h

## Purpose
This header declares the low-level ULPI interface registration contract between a controller-side bus implementation and ULPI PHY devices.

## Important APIs/Data Structures
`struct ulpi_ops` contains `read` and `write` callbacks taking a `struct device`, register address, and value. `ulpi_register_interface` creates/registers a ULPI device from a device and ops table; `ulpi_unregister_interface` removes it.

## Control Flow
Controller glue supplies ops, registers an interface, and later unregisters it. Higher-level ULPI driver code uses those ops indirectly through `ulpi_read` and `ulpi_write`.

## Dependencies
It depends on `linux/types.h` and forward declarations of `struct ulpi` and `struct device`.

## Integration Points
This is the boundary between USB controller register access mechanics and ULPI PHY driver matching.

## Risks
The ops must remain valid for the registered interface lifetime. Read/write callbacks return `int`, so callers must distinguish negative errors from byte values.

## Test/Build Signals
Signals include controller glue builds, successful interface registration, and PHY drivers discovering devices over the registered ULPI access path.
