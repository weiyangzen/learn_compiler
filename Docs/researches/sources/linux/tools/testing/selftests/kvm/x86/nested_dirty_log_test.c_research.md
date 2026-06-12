# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_dirty_log_test.c

## Purpose
Tests dirty logging for memory dirtied by L2, ensuring KVM marks L1 GFNs dirty even when L2 uses aliased GPAs through nested TDP.

## Important APIs/Data Structures
Uses `KVM_MEM_LOG_DIRTY_PAGES`, `TEST_MEM_SLOT_INDEX`, four test pages, nested VMX/SVM helpers, TDP mapping helpers, dirty bitmap APIs, and sync flags for read fault, write fault, and no fault.

## Control Flow
`test_dirty_log()` creates an L1 guest, optionally enables nested TDP, adds a dirty-logged memory slot, maps normal and aliased addresses, and sets dirty bits in guest or nested PTEs. L2 reads/writes pages and syncs after each expected fault/no-fault. Host resets memory contents, fetches the dirty log at every sync, and verifies only the underlying L1 physical page is dirty and written as expected. It runs without TDP and again with TDP when available.

## Dependencies
Requires VMX or SVM nested support; nested TDP case requires KVM TDP support.

## Integration Points
Exercises L2 memory accesses, L1 GPA dirty accounting, nested page tables, guest PTE dirty bits, and KVM dirty bitmap retrieval.

## Risks
Correctness depends on deliberate alias mapping and dirty-bit setup. Misconfigured mappings could produce false positives.

## Test/Build Signals
Passing means every sync's dirty bitmap and backing memory contents match the expected page/fault type.
