# Research: sources/linux/drivers/counter/counter-sysfs.h

## Purpose
This header exposes the single internal entry point for constructing the sysfs view of a Counter device. It keeps `counter-core.c` decoupled from the large implementation in `counter-sysfs.c`.

## Important APIs/Data Structures
- `int counter_sysfs_add(struct counter_device *const counter);`
- The only referenced data structure is `struct counter_device` from `<linux/counter.h>`.

## Control Flow
- The header has no executable logic.
- Its declaration is consumed by `counter_add()` in `counter-core.c`, which calls `counter_sysfs_add()` before publishing the device with `cdev_device_add()`.

## Dependencies
- Depends solely on `<linux/counter.h>` and the local include guard `_COUNTER_SYSFS_H_`.

## Integration Points
- Connects the Counter core lifecycle to the sysfs attribute generator.
- Not meant as a direct hardware-driver interface; drivers integrate through `struct counter_device` metadata, not by calling this helper themselves in the normal path.

## Risks
- As a thin declaration header, its main risk is contract drift: any signature change in `counter-sysfs.c` must stay synchronized with callers.
- Because sysfs creation happens before the device is added, failures surfaced through this API abort registration for the whole Counter device.

## Test/Build Signals
- Build correctness is indicated by successful compilation and linkage between `counter-core.c` and `counter-sysfs.c`.
- No dedicated tests or configuration entries exist for this header alone.
