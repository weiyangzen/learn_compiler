# Research: sources/linux/tools/testing/selftests/namespaces/listns_efault_test.c

## Purpose
This file tests `listns()` error handling for invalid user buffers, especially partial faults that occur after one or more namespace IDs have already been copied. It also races those faults against mount namespace teardown to validate cleanup outside sensitive kernel iteration regions.

## Important APIs/Data Structures
The core request object is `struct ns_id_req`, passed to `sys_listns()` from `wrappers.h`. Tests use page-aligned `mmap()` buffers, `munmap()` to create an unmapped second page, and pointer arithmetic to place `__u64 *ns_ids` near the page boundary. Process creation uses pidfd helpers from `../pidfd/pidfd.h`, and synchronization uses socketpairs.

## Control Flow
The partial-fault tests map two pages, unmap the second, and pass a buffer that allows a small number of successful `__u64` writes before faulting. A separate iterator process repeatedly calls `listns()` until killed, while the parent creates children in new mount namespaces, performs tmpfs mounts, and signals those children to exit. The complete-fault and null-buffer tests directly assert `EFAULT`. The mount-filtered case uses `CLONE_NEWNS` to focus the race on mount namespace cleanup.

## Dependencies
The tests depend on `listns()` availability, anonymous memory mapping, pidfd child creation, mount namespace creation, tmpfs mounting, and no-interrupt I/O helpers from the pidfd utilities. They include the kselftest harness and local `wrappers.h`.

## Integration Points
This suite targets kernel `listns()` copy-to-user and namespace cleanup behavior. It complements `listns_test.c` functional coverage and `stress_test.c` load coverage by concentrating on fault injection and teardown races.

## Risks
The race-oriented tests can be sensitive to permissions for `CLONE_NEWNS` and tmpfs mounts. They kill iterator children with `SIGKILL`; failure to cleanly close pidfds or socketpairs would affect later tests. Comments in the source mention `EINVAL` for one partial-fault scenario, but the direct complete-fault and null-buffer tests assert `EFAULT`.

## Test/Build Signals
`ENOSYS` from `listns()` is a skip. Passing signals include `EFAULT` for invalid buffers and successful survival of repeated listns calls during namespace destruction, with the iterator process ending via `SIGKILL` as expected.
