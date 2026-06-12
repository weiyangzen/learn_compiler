# Research: sources/linux/drivers/siox/siox.h

## Purpose
Defines the private SIOX master structure and master registration API used by SIOX bus master drivers.

## Important APIs/Data Structures
The key structure is `struct siox_master`, containing driver-provided fields `busno`, `pushpull`, and optional `poll_interval`, plus framework-private locking, device list, buffers, status, timing, and polling thread fields. Inline helpers are `to_siox_master`, `siox_master_get_devdata`, and `siox_master_put`. Declared APIs allocate and register masters, including devm variants.

## Control Flow
This header has no runtime control flow. The core fills and consumes the private fields during master registration, polling, device management, and unregister. Master drivers fill the public fields before calling registration.

## Dependencies
Depends on Linux kernel, kthread, and public `<linux/siox.h>` definitions. It is private to the `drivers/siox` implementation files.

## Integration Points
Included by `siox-core.c` and `siox-bus-gpio.c`. The GPIO bus driver uses `siox_master_get_devdata` to access its private storage allocated after `struct siox_master`.

## Risks
Although marked framework-private, the structure is visible to in-directory master drivers; misuse of buffer/list/thread fields can break core invariants. The `pushpull` callback must obey buffer lengths and may sleep depending on the master implementation.

## Test/Build Signals
Build both `siox-core.o` and `siox-bus-gpio.o` to verify structure/API agreement. Runtime validation comes from successful master allocation, devdata access, poll-thread operation, and master unregister cleanup.
