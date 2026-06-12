# Research: sources/linux/include/uapi/linux/userfaultfd.h

## Purpose
This header defines the userfaultfd ABI for handling page faults in userspace, negotiating features, registering memory ranges, and resolving faults with copy, zero-page, continue, write-protect, poison, wake, and move operations.

## Important APIs/Data Structures
Constants include `UFFD_API`, supported register modes, feature masks, ioctl bitmasks, event IDs, pagefault flags, and syscall flag `UFFD_USER_MODE_ONLY`. Ioctls include `UFFDIO_API`, `UFFDIO_REGISTER`, `UFFDIO_UNREGISTER`, `UFFDIO_WAKE`, `UFFDIO_COPY`, `UFFDIO_ZEROPAGE`, `UFFDIO_MOVE`, `UFFDIO_WRITEPROTECT`, `UFFDIO_CONTINUE`, and `UFFDIO_POISON`. `struct uffd_msg` is the read-event layout. Other structures define API negotiation, ranges, registration, copy, zeropage, write-protect, continue, poison, and move operations.

## Control Flow
Userspace creates a userfaultfd, negotiates `UFFDIO_API`, registers memory ranges and modes, polls or reads `uffd_msg` events, resolves page faults with the appropriate ioctl, and wakes blocked faulting threads unless using DONTWAKE modes. Optional events report fork, remap, remove, and unmap changes.

## Dependencies
It includes `linux/types.h` and relies on ioctl macros from the exported include environment.

## Integration Points
It integrates memory managers, live migration systems, checkpoint/restore tooling, garbage collectors, and virtual-machine monitors with Linux page-fault handling.

## Risks
Feature negotiation is mandatory because ioctls and modes vary by range and kernel support. Several ioctl output fields must remain at the end of structs because the kernel writes them after copying input.

## Test/Build Signals
Build signals include structure layout and ioctl encoding checks. Runtime signals include API negotiation, registration for missing/WP/minor modes, delivery of pagefault events, successful fault resolution, and correct behavior for optional fork/remap/remove/unmap events.
