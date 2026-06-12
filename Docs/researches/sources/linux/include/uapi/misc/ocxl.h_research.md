# Research: sources/linux/include/uapi/misc/ocxl.h

## Purpose
Defines the OpenCAPI (OCXL) misc-device ioctl and event ABI.

## Important APIs/data structures
Exports event types, event header and XSL fault event structs, attach/metadata/P9 wait/features/IRQ fd ioctl structs, feature flags, magic number, and ioctls for attach, IRQ allocate/free/set-fd, metadata, P9 wait, and features.

## Control flow
User space attaches to an OCXL context, queries metadata/features, allocates IRQs, associates IRQs with eventfds, optionally enables P9 wait, and reads kernel events describing faults or other notifications.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`.

## Integration points
Used by OCXL accelerator libraries, Power platform drivers, eventfd-based interrupt handling, and accelerator management tools.

## Risks
Fault events and MMIO/PASID metadata must be exact. IRQ fd ownership and attach flags are security-sensitive for accelerator access.

## Test/build signals
Signals include attach/query ioctls, IRQ allocation and eventfd delivery, metadata validation, feature discovery, and fault event parsing tests.
