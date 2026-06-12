# Research: sources/linux/tools/testing/selftests/kvm/x86/nx_huge_pages_test.c

## Purpose
Tests KVM NX huge page splitting, reclaim, and VM-level disabling through `KVM_CAP_VM_DISABLE_NX_HUGE_PAGES`.

## Important APIs/Data Structures
Uses hugetlb memory slot `HPAGE_SLOT`, VM stats `pages_2m` and `nx_lpage_splits`, `__vm_disable_nx_huge_pages()`, `virt_map_level()`, and a magic token required from the wrapper script.

## Control Flow
Guest reads from two huge pages, executes from two huge pages, reads again, and syncs after each access. Host checks 2M mapping and split counters after each vCPU run. With NX huge pages enabled, executing from huge pages causes 4K splits and increments split stats; reclaim later removes split accounting. With NX huge pages disabled, execution should not split and all three pages can remain huge. The test runs both modes, with permission expectations controlled by `-r`.

## Dependencies
Requires VM disable NX huge pages capability, hugetlb memory, configured KVM module parameters, and wrapper-provided magic token.

## Integration Points
Connects guest execute/read accesses, KVM huge-page stats, per-VM NX huge page disablement, and KVM reclaim timing.

## Risks
Must be run through the shell wrapper for module parameter and hugepage setup. CAP_SYS_BOOT determines disable behavior.

## Test/Build Signals
Passing means page and split counters exactly match each access phase in both enabled and disabled modes.
