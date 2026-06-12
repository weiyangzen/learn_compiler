# Research: sources/linux/tools/testing/selftests/mm/merge.c

## Purpose
This harness stress-tests VMA merge behavior across `mprotect()`, `mmap()`, `mremap()`, KSM process merging, forked anonymous VMAs, uprobes, and `mseal()`. It primarily verifies when adjacent VMAs should or should not coalesce after operations that alter protections, placement, anon_vma state, or sealing.

## Important APIs/data structures
Two fixtures, `merge` and `merge_with_fork`, hold page size, a fixed-address carveout, and a `struct procmap_fd` used with `open_self_procmap()` and `find_vma_procmap()`. Helpers include `map_carveout()`, `do_fork()`, and a guarded `sys_mseal()` wrapper. Kernel interfaces under test include `mmap()`, `mprotect()`, `mremap()`, `munmap()`, `prctl(PR_SET_MEMORY_MERGE)`, `perf_event_open()` for uprobes, and `mseal()`.

## Control flow
Fixture setup reserves a 30-page `PROT_NONE` region and opens the procmap query interface. Tests build specific VMA layouts inside the carveout, fault selected pages to create anon_vma state, perform protection or remap operations, then query procmap bounds to confirm the final VMA merge or non-merge shape. Fork variants run each scenario in forked and unforked modes to validate anon_vma propagation rules.

## Dependencies
The file depends on `kselftest_harness.h`, `vm_util.h`, procmap query helpers, Linux `mremap` flags, optional KSM process merge prctl, optional `mseal`, and optional uprobe event-source sysfs. Uprobe coverage requires `perf_event_open()` support and `/sys/bus/event_source/devices/uprobe/type`.

## Integration points
It is an mm selftest that directly targets VMA management internals through user-visible syscalls. Procmap query integration is central: pass/fail decisions are based on VMA start/end after operations, not merely syscall success.

## Risks
The scenarios are sensitive to exact VMA layout and fixed-address mapping results. Optional subsystems can skip individual tests. Fork tests depend on child reopening procmap state. Because the file exercises merging after many operations, small kernel changes in VMA policy can affect many assertions.

## Test/build signals
`TEST_HARNESS_MAIN` runs all tests and variants. Passing signals are successful syscall sequences plus procmap ranges matching the expected merged or separated extents. Skips occur for unsupported KSM memory merge, missing `mseal`, or unavailable uprobe sysfs.
