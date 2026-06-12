# Research: sources/gcc/libvtv/testsuite/libvtv.mempool.cc/mempool_negative.cc

## Purpose
This testcase validates the negative side of the custom VTV memory pool: once pool pages are protected, writes into allocated objects should fault. It also checks alignment and data preservation across a range of allocation sizes.

## Important APIs/Data Structures
- Important APIs are `__VLTChangePermission`, `__vtv_malloc_init`, `__vtv_malloc`, `__vtv_free`, `__vtv_malloc_unprotect`, and `__vtv_malloc_protect`.
- `mempoke` is the key helper: it deliberately performs harmless writes to the first and last bytes of a region and expects `SIGSEGV` both times.

## Control Flow
`main` installs a `SIGSEGV` handler, enables writable bookkeeping, initializes the allocator, and then alternates between writable phases for allocation and protected phases where `mempoke` must fault.
It repeats that pattern for small, medium, and larger object sizes while also checking alignment and preserved contents.

## Dependencies
It depends on signals, `setjmp`, `memset`, VTV allocator headers, and the permission-control interface from `vtv-change-permission.h`.

## Integration Points
This file directly exercises the pool implementation in `vtv_malloc.cc`, which is used by the runtime's hash sets and symbol-unification tables.

## Risks
- The test assumes synchronous `SIGSEGV` behavior and page protections that are stable on the host OS.
- `siglongjmp` from the signal handler is a deliberate test simplification, not a general-purpose pattern.

## Test/Build Signals
The signal is that every protected write attempt faults exactly once per probe site, while writable phases still allow initialization and verification.
