# Research: sources/linux/include/linux/mcb.h

## Purpose
Declares the MEN Chameleon Bus core interfaces used to represent FPGA-discovered devices, buses, carriers, and drivers. It provides driver-model wrappers, resource accessors, IRQ lookup, and bus registration helpers.

## Important APIs/Data Structures
- `struct mcb_bus` models a Chameleon bus with carrier device, bus number, FPGA revision/model/name, and IRQ callback.
- `struct mcb_device` represents one discovered device with device ID, instance/group metadata, IRQ, memory resources, and associated driver.
- `struct mcb_driver` wraps a Linux `device_driver` with ID table, probe/remove callbacks, and optional shutdown.
- Helper APIs convert devices/drivers, get/set driver data, request resources, get IRQs, register/unregister buses and drivers, and add devices.

## Control Flow
A carrier creates/registers an `mcb_bus`, parses a Chameleon table into `mcb_device` instances, and adds them to the bus. Matching `mcb_driver` instances probe devices by ID. Drivers request memory/IRQ resources and detach through remove/unregister paths.

## Dependencies
Includes module device-table definitions, the Linux device model, and IRQ return types. It relies on resource structures through normal kernel device infrastructure.

## Integration Points
Connects MEN FPGA carrier drivers, Chameleon table enumeration, and function drivers. The `module_mcb_driver()` style registration pattern lets device drivers integrate with module init/exit conventions.

## Risks
Enumeration metadata comes from FPGA tables, so malformed instance/group/resource data can expose wrong MMIO or IRQ resources. Drivers must respect `is_added` state and normal resource ownership. Carrier-specific `get_irq` callbacks are a portability boundary.

## Test/Build Signals
Build signals include MCB core and function drivers compiling with matching ID tables. Runtime validation should cover bus registration, table parsing, resource retrieval, IRQ lookup, driver probe/remove, and carrier teardown.
