# Research: sources/linux/tools/testing/selftests/kvm/dirty_log_test.c

## Purpose
This selftest validates KVM dirty page logging correctness across classic `KVM_GET_DIRTY_LOG`, get-plus-clear logging, and dirty-ring logging. It verifies dirty bitmaps/ring entries match guest writes and that clean pages do not contain current-iteration data.

## Important APIs/Data Structures
- Shared guest/host globals include `host_page_size`, `guest_page_size`, `guest_num_pages`, `iteration`, `nr_writes`, and `vcpu_stop`.
- `enum log_mode_t` selects `dirty-log`, `clear-log`, `dirty-ring`, or all modes.
- `struct log_mode` provides per-mode support, VM setup, dirty collection, and after-run hooks.
- Dirty ring helpers use `struct kvm_dirty_gfn`, acquire/release flag access, and `kvm_vm_reset_dirty_ring()`.

## Control Flow
`main()` initializes semaphores, parses iteration, interval, physical offset, guest mode, dirty ring count, and logging mode, then runs selected modes for each guest mode. `run_test()` creates a VM, adds a logged test memslot near high guest physical memory unless overridden, maps it at a fixed guest virtual address, starts one vCPU thread, and iterates. Each iteration syncs the iteration number, lets the guest write random pages until time and minimum-write thresholds are met, optionally harvests dirty ring entries while running, stops the vCPU, collects a final dirty set, and verifies memory values against dirty state. The guest continuously writes the current iteration number to random host-page-aligned pages until `vcpu_stop`.

## Dependencies
The file depends on KVM utility helpers, guest mode support, processor architecture write helper `vcpu_arch_put_guest`, ucall synchronization, semaphores, pthreads, Linux bitmap/bitops, and atomic/barrier primitives.

## Integration Points
Classic modes use `kvm_vm_get_dirty_log()` and optionally `kvm_vm_clear_dirty_log()`. Dirty-ring mode enables ring logging before vCPU creation with `vm_enable_dirty_ring()`, maps the vCPU ring with `vcpu_map_dirty_ring()`, handles `KVM_EXIT_DIRTY_RING_FULL`, and resets collected entries. Guest mode iteration uses `for_each_guest_mode()`.

## Risks
Dirty ring has subtle timing where the last recorded GFN may not yet have the new memory value; the file tracks `dirty_ring_last_page` and previous-iteration last page to avoid false failures. s390x has special first-touch behavior and disables dirty-ring coverage. Bitmap collection while the guest is running is destructive, so the code restricts repeated collection for non-ring modes.

## Test/Build Signals
Unsupported log modes are skipped per mode. The test asserts positive iterations and intervals. Passing output includes per-iteration dirty/clean/write counts and total bits checked without `TEST_FAIL`.
