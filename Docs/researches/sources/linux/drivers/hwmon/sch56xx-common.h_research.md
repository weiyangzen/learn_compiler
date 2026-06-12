# Research: sources/linux/drivers/hwmon/sch56xx-common.h

## Purpose
This header declares the shared SCH56xx helper API used by SCH5627 and SCH5636 hwmon drivers. It provides prototypes for regmap initialization, virtual-register access, multi-byte register helpers, and watchdog registration.

## Important APIs/Data Structures
- `devm_regmap_init_sch56xx()` creates a managed regmap for SCH56xx virtual registers.
- `sch56xx_regmap_read16()` and `sch56xx_regmap_write16()` provide little-endian 16-bit helpers over 8-bit regmap registers.
- `sch56xx_read_virtual_reg()`, `sch56xx_write_virtual_reg()`, `sch56xx_read_virtual_reg16()`, and `sch56xx_read_virtual_reg12()` expose the common mailbox transport.
- `sch56xx_watchdog_register()` lets chip drivers attach a watchdog using their device, base address, revision, and I/O lock.
- `struct sch56xx_watchdog_data` is forward-declared for common-code encapsulation.

## Control Flow
The header has no runtime control flow. It defines the contract consumed by chip-specific files and implemented by `sch56xx-common.c`.

## Dependencies
The declarations depend on `linux/mutex.h` and `linux/regmap.h`; consumers must also provide a `struct device` declaration through their includes before using some prototypes.

## Integration Points
`sch5627.c` includes this header to initialize regmap and register a watchdog. `sch5636.c` includes it for direct virtual-register access and watchdog registration. The common C file includes it to keep implementations aligned with exported prototypes.

## Risks
Because the header exports low-level register accessors, consumers must provide their own serialization when accessing mailbox registers. The API exposes raw addresses and register numbers, so misuse can affect unrelated hardware state.

## Test/Build Signals
Build signals are compile-time: prototypes must match exported implementations and all consumers must include the header successfully. Runtime validation is tied to the C implementation and chip-specific users rather than the header itself.
