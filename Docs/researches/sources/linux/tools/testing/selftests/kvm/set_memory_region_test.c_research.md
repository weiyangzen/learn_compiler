# Research: sources/linux/tools/testing/selftests/kvm/set_memory_region_test.c

## Purpose
This selftest validates KVM memory-slot manipulation and user-memory-region UAPI edge cases. It covers invalid flags, maximum memslot counts, x86 in-use memslot move/delete behavior, guest_memfd/private memslot validation, and MMIO during event vectoring.

## Important APIs/data structures
`MEM_REGION_SIZE` is 2 MiB to satisfy s390 alignment and x86 large-page assumptions. On x86, `MEM_REGION_GPA`, `MEM_REGION_SLOT`, a vCPU worker thread, and a semaphore coordinate guest access while host code moves or deletes the slot. Generic tests use `KVM_SET_USER_MEMORY_REGION`, `KVM_SET_USER_MEMORY_REGION2`, `KVM_CAP_NR_MEMSLOTS`, `KVM_MEM_LOG_DIRTY_PAGES`, `KVM_MEM_READONLY`, and `KVM_MEM_GUEST_MEMFD`.

## Control flow
On x86, `test_zero_memory_regions()` runs a vCPU without memory and expects an internal error, and `test_mmio_during_vectoring()` points the IDT at MMIO and expects delivery-event internal error reporting. `test_invalid_memory_region_flags()` checks every flag bit against supported and v2-only rules, plus dirty-log/read-only rejection for private memslots. `test_add_max_memory_regions()` fills all slots up to `KVM_CAP_NR_MEMSLOTS` and verifies one more slot fails. x86 private-memory tests validate guest_memfd fd ownership, offset alignment, and overlap detection. The move/delete loops run a guest spinning on a GPA while the host moves or deletes an active memslot, with optional disabling of the slot-zap quirk.

## Dependencies
The file depends on KVM selftest VM/memslot helpers, pthreads, semaphores, x86 descriptor helpers for x86-only paths, guest_memfd support for private-memory tests, and architecture guards for supported memory flags.

## Integration points
It exercises the central KVM userspace memory-region API used by all VMMs. The x86 in-use tests integrate MMIO exits, guest page-table invalidation, memslot movement/deletion, and quirk control through `KVM_CAP_DISABLE_QUIRKS2`.

## Risks
The source excerpt contains a duplicated `else` in the x86 branch of `test_invalid_memory_region_flags()`, which would be a build blocker if present as-is. In-use move/delete behavior is race-sensitive and uses sleeps to widen windows. Private-memory tests only run when both guest_memfd and the software-protected VM type are available.

## Test/build signals
There is no kselftest plan; failures are assertions. Generic builds should always run invalid-flag and max-slot tests. x86 builds additionally run zero-memory, vectoring, guest_memfd, and repeated move/delete scenarios.
