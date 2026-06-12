# Research: sources/linux/tools/testing/selftests/kvm/mmu_stress_test.c

## Purpose
Stress-tests KVM MMU behavior with many memslots, large guest memory, concurrent vCPUs, page-table resets, host `mprotect()` transitions, EFAULT handling, slot deletion, and notifier cleanup.

## Important APIs/Data Structures
- `guest_code()` performs staged guest writes, reads, read-only fault loops, and final writes across assigned GPA ranges.
- `struct vcpu_info` gives each vCPU its range.
- Global atomics `rendezvous` and `nr_ro_faults` coordinate host/vCPU phases.
- `vcpu_worker()` runs one vCPU through stages 0-4 and handles expected EFAULTs.
- `spawn_workers()`, `rendezvous_with_vcpus()`, and `calc_default_nr_vcpus()` manage worker threads and phase timing.
- `main()` creates large memslots, maps them, runs phases, toggles backing memory protections, removes slots, unmaps backing, and exits without full cleanup intentionally.

## Control Flow
The host creates a VM with memory above 4GiB, maps many memslots to a shared backing file, prefaults memory, and identity-maps guest memory. vCPU workers rendezvous at phase boundaries. Guests write memory twice, with x86 toggling CR0.WP between runs to force an MMU context reset, then read memory. The host changes backing memory to read-only; vCPUs loop on writes until all see EFAULT, optionally advance PC to validate every write fault, then the host restores write permission and vCPUs complete. Finally the host deletes even slots and unmaps part of the backing to verify reference release.

## Dependencies
Includes pthreads, semaphores, atomics, Linux sizes, KVM utilities, guest modes, processor helpers, and ucall support. Uses architecture-specific instruction skipping for x86 and arm64; x86 maps memory using 1GiB pages.

## Integration Points
This test drives common VM creation, memslot installation, page mapping, vCPU register manipulation, ucall syncs, and host mmap/mprotect interactions. It is a direct stress consumer of the x86 processor mapping helpers when built on x86.

## Risks
The test is intentionally resource-heavy and can be sensitive to MAXPHYADDR, available memory, memslot count, host page size, and CPU count. Stage 3 behavior differs across architectures because only x86 and arm64 skip faulting instructions to validate all writes. It deliberately omits full cleanup at exit to test mmu-notifier release paths.

## Test/Build Signals
Runtime output reports durations for run1, reset, run2, read-only, and read-write phases. Assertions validate expected `UCALL_SYNC` stages, expected `-EFAULT` on read-only writes, and successful worker joins.
