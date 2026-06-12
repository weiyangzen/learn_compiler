# Research: sources/linux/tools/testing/selftests/kvm/guest_memfd_test.c

## Purpose
This selftest validates KVM guest_memfd file semantics, flags, mmap support, fallocate behavior, NUMA policy behavior, fault behavior, and guest access through `KVM_MEM_GUEST_MEMFD`.

## Important APIs/Data Structures
- `page_size` stores host page size and is used for all alignment checks.
- Guest_memfd flags come from `KVM_CAP_GUEST_MEMFD_FLAGS`, especially `GUEST_MEMFD_FLAG_MMAP` and `GUEST_MEMFD_FLAG_INIT_SHARED`.
- `__gmem_test`/`gmem_test` macros create a guest_memfd, run one focused test, and close it.
- `test_guest_memfd_guest()` maps a guest_memfd-backed memslot into a live VM.

## Control Flow
`main()` requires `KVM_CAP_GUEST_MEMFD`, determines VM types from `KVM_CAP_VM_TYPES` or defaults to the default type, runs `test_guest_memfd()` for each VM type, then runs a live guest memory test. File tests reject read/write/pread/pwrite, validate invalid sizes and flags, check mmap behavior according to flags, test COW rejection, SIGBUS beyond accessible/private ranges, fstat size and block size, fallocate alignment and bounds, and invalid hole punching. With shared mmap support, it also tests hole punching zeroes mappings, NUMA allocation/policy, and that `MADV_COLLAPSE` is rejected. The guest test maps shared-initialized guest_memfd into slot 1, writes 0xaa from host mmap, has the guest verify and overwrite with 0xff, then verifies from the host.

## Dependencies
The file depends on KVM guest_memfd helpers, NUMA wrappers in `numaif.h`, Linux `fallocate`/bitmap/size definitions, mmap/madvise system calls, and ucall helpers.

## Integration Points
It integrates with `vm_create_guest_memfd()`, `vm_check_cap(KVM_CAP_GUEST_MEMFD_FLAGS)`, `vm_set_user_memory_region2()` with `KVM_MEM_GUEST_MEMFD`, host shared mmap of guest_memfd, and guest virtual mapping via `virt_map()`.

## Risks
NUMA tests are skipped on single-node systems, reducing coverage. Hugepage collapse behavior depends on transparent hugepage size and page alignment. Flag coverage depends on per-VM-type capabilities. Fault tests intentionally expect SIGBUS, so signal handling correctness in test utilities matters.

## Test/Build Signals
Unsupported `KVM_CAP_GUEST_MEMFD` skips. Passing requires expected failures for unsupported operations and successful live guest read/write verification through `UCALL_DONE`.
