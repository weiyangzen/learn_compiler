# Research: sources/linux/tools/testing/selftests/kvm/pre_fault_memory_test.c

## Purpose
Tests the `KVM_PRE_FAULT_MEMORY` vCPU ioctl, including normal prefaulting, partial ranges, out-of-slot behavior, private memory, software-protected VM types, and racing memslot deletion/recreation.

## Important APIs/Data Structures
- `guest_code()` reads each page in the test range and reports done.
- `struct slot_worker_data` coordinates the racing slot deletion worker.
- `delete_slot_worker()` deletes the test slot after prefault starts and recreates it when asked.
- `pre_fault_memory()` drives `KVM_PRE_FAULT_MEMORY`, handles `EINTR`, coordinates slot recreation, and validates remaining bytes and errno.
- `__test_pre_fault_memory()` creates the VM, places a slot near max GPA, maps it, optionally marks it private, runs three prefault cases, and verifies guest reads.
- `test_pre_fault_memory()` gates typed VM tests by `KVM_CAP_VM_TYPES`.

## Control Flow
Main requires `KVM_CAP_PRE_FAULT_MEMORY`, then runs default and x86 software-protected variants. Each test creates one vCPU, adds a test memslot, maps it into guest VA, optionally marks it private, and invokes prefault ranges while a worker concurrently deletes and later recreates the slot. Prefault retries on `EINTR` and after recreation when needed. Expected results distinguish fully covered ranges from ranges that leave one page unprefaulted and fail with `ENOENT`.

## Dependencies
Includes Linux sizes, KVM utility, processor helpers, and pthreads. Uses `KVM_PRE_FAULT_MEMORY`, `KVM_MEM_GUEST_MEMFD`, VM memory private-state helpers, and x86 typed VM constants when available.

## Integration Points
Exercises newer KVM prefault ioctl behavior through the common vCPU ioctl wrappers and VM memslot APIs. It also checks that guest execution after prefaulting can read the mapped range and report via ucall.

## Risks
The race is timing-dependent by design, though the code retries to produce a stable result after slot recreation. Private-memory behavior depends on guest_memfd support for the selected VM type. The expected-left checks require exact KVM range-size update semantics.

## Test/Build Signals
Skip signal is missing `KVM_CAP_PRE_FAULT_MEMORY` or missing typed VM support. Pass signal is all prefault cases matching expected remaining size and guest `UCALL_DONE`.
