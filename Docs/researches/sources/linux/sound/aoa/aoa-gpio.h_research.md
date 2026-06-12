# Research: sources/linux/sound/aoa/aoa-gpio.h

## Purpose
Defines the GPIO abstraction used by AOA fabrics and codecs to mute outputs, reset hardware, and receive jack-detect notifications.

## Important APIs/Data Structures
Important types are `notify_func_t`, `enum notify_type`, `struct gpio_methods`, `struct gpio_notification`, and `struct gpio_runtime`.

## Control Flow
No implementation flow exists; method pointers define init/exit, amp mute/restore, per-output setters/getters, hardware reset, notification registration, and detect queries.

## Dependencies
Depends on workqueue and mutex definitions for deferred jack notifications.

## Integration Points
Included by `aoa.h` and implemented by GPIO backends in `gpio-feature.c` and `gpio-pmf.c`; layout fabric passes `gpio_runtime` records to codecs.

## Risks
Method implementations must obey notification ownership semantics and run callbacks in process context through work items. Runtime records combine fabric-assigned device nodes with backend-private state.

## Test/Build Signals
Compile signal is consistent struct usage across AOA core/fabric/GPIO files. Runtime signals are headphone, line-in, and line-out detect notifications and mute/reset behavior.
