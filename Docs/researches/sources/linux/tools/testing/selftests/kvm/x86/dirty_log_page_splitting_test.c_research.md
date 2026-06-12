# Research: sources/linux/tools/testing/selftests/kvm/x86/dirty_log_page_splitting_test.c

## Purpose
Validates KVM eager page splitting behavior for dirty logging when using huge-page-backed guest memory, with and without manual dirty-log protection.

## Important APIs/Data Structures
Uses memstress helpers, `struct kvm_page_stats`, VM stats `pages_4k`, `pages_2m`, `pages_1g`, `KVM_MEM_LOG_DIRTY_PAGES`, and `KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2`. Global iteration counters coordinate vCPU threads.

## Control Flow
`run_test()` creates a two-vCPU memstress VM with two memory slots, starts worker vCPU threads, records page stats after initial population, enables dirty logging, runs two dirtying iterations, fetches/clears dirty logs as applicable, disables dirty logging, repopulates, and compares huge-page counts. `main()` requires `eager_page_split` and `tdp_mmu`, runs default guest modes, then repeats with manual dirty-log caps if supported.

## Dependencies
Depends on hugetlb-style backing for reliable huge pages, TDP MMU, eager page splitting, pthreads, memstress, and guest mode helpers.

## Integration Points
Covers dirty logging slot operations, manual dirty log protection, memstress vCPU orchestration, KVM VM stats, and guest-mode iteration framework.

## Risks
Transparent huge pages are best effort. Busy-wait synchronization and host memory fragmentation can affect reliability.

## Test/Build Signals
Success requires all huge pages split at the expected phase and restored after dirty logging is disabled and pages are faulted back in.
