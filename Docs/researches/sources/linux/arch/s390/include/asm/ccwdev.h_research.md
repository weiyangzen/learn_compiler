# Research: sources/linux/arch/s390/include/asm/ccwdev.h

## Purpose
Declares the core channel-attached device model used by CCW drivers. It describes devices, IDs, driver callbacks, and online/offline control points for classic s390 I/O.

## Important APIs/Data Structures
- `struct irb`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ccw1`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ccw_dev_id`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ccw_device`: named data layout or tagged type defined here and consumed by other s390 code.
- `uc_todo()`: visible helper or internal step that shapes how callers use this file.
- `ccw_driver_register()`: visible helper or internal step that shapes how callers use this file.
- `ccw_driver_unregister()`: visible helper or internal step that shapes how callers use this file.
- `ccw_device_set_options_mask()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/device.h>`, `<linux/mod_devicetable.h>`, `<asm/chsc.h>`, `<asm/fcx.h>`, `<asm/irq.h>`, `<asm/schid.h>`, `<linux/mutex.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `uc_todo`, `ccw_driver_register`, `ccw_driver_unregister`, `ccw_device_set_options_mask`, `struct irb`, `struct ccw1`, `struct ccw_dev_id`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_S390_CCWDEV_H_`, `CCW_DEVICE`, `CCW_DEVICE_DEVTYPE`, `PE_NONE`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
