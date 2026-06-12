# Research: sources/linux/tools/include/uapi/linux/userfaultfd.h

## Purpose
This header defines the userfaultfd ABI for receiving userspace page-fault events and resolving missing, write-protected, minor, moved, continued, zeroed, or poisoned memory ranges.

## Important APIs/Data Structures
Key constants include `UFFD_API`, `UFFD_API_FEATURES`, ioctl bitmasks, `USERFAULTFD_IOC_NEW`, and `UFFDIO_*` ioctl commands. `struct uffd_msg` is the packed read event format for pagefault, fork, remap, remove, and unmap events. Configuration and operation structs include `uffdio_api`, `uffdio_range`, `uffdio_register`, `uffdio_copy`, `uffdio_zeropage`, `uffdio_writeprotect`, `uffdio_continue`, `uffdio_poison`, and `uffdio_move`.

## Control Flow
Runtime flow is: create a userfaultfd, negotiate `UFFDIO_API`, register ranges and modes, poll/read `uffd_msg` events, then resolve faults using range ioctls such as copy, zeropage, continue, writeprotect, poison, wake, or move.

## Dependencies
It includes `<linux/types.h>` and uses ioctl macros expected from the broader UAPI include environment.

## Integration Points
It is used by live migration, post-copy migration, garbage collectors, memory managers, CRIU, and tests that need user-controlled page-fault handling.

## Risks
Packed event layout and ioctl direction comments are ABI-sensitive. Feature negotiation is mandatory because kernels expose different modes. Incorrect fault resolution can deadlock faulting threads or corrupt memory contents.

## Test/Build Signals
Build signals include userfaultfd samples and migration tools compiling. Runtime validation should cover API negotiation, missing and write-protect faults, polling/read event ordering, and unsupported-feature fallback.
