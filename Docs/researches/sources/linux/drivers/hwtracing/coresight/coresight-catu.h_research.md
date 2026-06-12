# Research: sources/linux/drivers/hwtracing/coresight/coresight-catu.h

## Purpose
This header defines the CATU register map, bit fields, driver-private state, generated register accessors, and the helper predicate used by other CoreSight code to identify CATU devices.

## Important APIs and Data Structures
- Register offsets include CONTROL, MODE, AXICTRL, IRQEN, SLADDR, INADDR, STATUS, and DEVARCH.
- Mode constants distinguish `CATU_MODE_PASS_THROUGH` from `CATU_MODE_TRANSLATE`.
- AXI protection/cache macros build the OS access value `CATU_OS_AXICTRL`.
- `struct catu_drvdata` holds clocks, MMIO base, CoreSight device pointer, IRQ, and a raw spinlock.
- `CATU_REG32()` and `CATU_REG_PAIR()` generate typed read/write helpers over `csdev_access`.
- `coresight_is_catu_device()` checks helper type/subtype and compiles false when CATU support is disabled.

## Control Flow
The header has no runtime control flow, but it shapes CATU driver execution by providing inlined register accessors used in enable/disable and status wait paths. The predicate is used by code that needs to recognize CATU helpers while remaining safe under optional Kconfig support.

## Dependencies
It includes `coresight-priv.h` for CoreSight access helpers and device subtype definitions. The predicate depends on `CONFIG_CORESIGHT_CATU`, `CORESIGHT_DEV_TYPE_HELPER`, and `CORESIGHT_DEV_SUBTYPE_HELPER_CATU`.

## Integration Points
`coresight-catu.c` uses the register accessors and constants to program hardware. TMC or helper-discovery code can use `coresight_is_catu_device()` to classify a `coresight_device` without open-coding type/subtype checks.

## Risks
Incorrect register offsets or bit definitions would directly corrupt CATU programming. The generated accessors assume `drvdata->csdev` and its `access` field are initialized before use. `CATU_OS_ARPROT` encodes non-secure data access assumptions that must remain aligned with the target SoC security model.

## Test and Build Signals
Successful compilation of the CATU driver validates macro expansion and type usage. Runtime register access can be checked through CATU sysfs management attributes and by observing CATU enter translate or pass-through mode without timeouts.
