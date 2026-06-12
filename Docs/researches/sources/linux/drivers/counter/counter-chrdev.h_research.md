# Research: sources/linux/drivers/counter/counter-chrdev.h

## Purpose
This header is the narrow internal interface between the Counter core and the Counter character-device implementation. It exists so `counter-core.c` can add and remove chrdev state without seeing the implementation details in `counter-chrdev.c`.

## Important APIs/Data Structures
- `int counter_chrdev_add(struct counter_device *const counter);`
- `void counter_chrdev_remove(struct counter_device *const counter);`
- The only imported type is `struct counter_device` from `<linux/counter.h>`.

## Control Flow
- The header itself has no runtime logic.
- In practice, `counter_alloc()` calls `counter_chrdev_add()` during early device setup, and `counter_device_release()` calls `counter_chrdev_remove()` during teardown.

## Dependencies
- Depends on `<linux/counter.h>` for the public Counter object definition.
- Protected by the local include guard `_COUNTER_CHRDEV_H_`.

## Integration Points
- Used by `counter-core.c` to bind lifecycle management to the chrdev implementation.
- Not exported to hardware drivers directly; the integration is intra-subsystem, not a public driver API by itself.

## Risks
- The API surface is intentionally tiny, so the main risk is lifecycle ordering: callers must only use it around a fully allocated `struct counter_device`.
- Because this header hides implementation details, any future need for richer teardown or reconfiguration would require changing both this contract and `counter-core.c`.

## Test/Build Signals
- Build signal is minimal but clear: if `counter-core.c` compiles and links, these declarations match the implementation.
- There are no tests or Kconfig entries specific to this header; correctness is inferred from successful Counter device allocation and destruction paths.
