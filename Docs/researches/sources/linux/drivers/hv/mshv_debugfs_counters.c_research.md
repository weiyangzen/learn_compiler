# Research: sources/linux/drivers/hv/mshv_debugfs_counters.c

## Purpose
This file is a data table for `mshv_debugfs.c`. It maps Hyper-V stats-page counter indexes to readable counter names for debugfs output.

## Important APIs/Data Structures
- `hv_hypervisor_counters[]` names hypervisor-wide counters such as logical processors, partitions, pages, and startup cost.
- `hv_lp_counters[]` names logical-processor counters such as runtime, interrupts, context switches, idle states, and scheduler-related values.
- `hv_partition_counters[]` names partition counters such as VP count, TLB sizes, GPA/device pages, device interrupt mappings, and nested counters on x86.
- `hv_vp_counters[]` names VP/thread counters including runtime, intercept counts, hypercall categories, forwarded intercepts, nested virtualization counters, scheduling counters, and root dispatch blocked state.

## Control Flow
The file has no executable control flow beyond static initialization. It is included directly into `mshv_debugfs.c`, and each debugfs show function iterates the appropriate array by index, skips NULL entries, and prints `stats->data[idx]` with the matching name.

## Dependencies
It intentionally depends on being included by `mshv_debugfs.c`; the `#ifndef MSHV_DEBUGFS_C` guard emits an error if compiled or included elsewhere. Counter content is conditional on `CONFIG_X86_64` versus `CONFIG_ARM64` because Hyper-V stats-page counter indexes differ by architecture.

## Integration Points
`mshv_debugfs.c` consumes all four arrays in `hv_stats_show()`, `lp_stats_show()`, `partition_stats_show()`, and `vp_stats_show()`. `mshv_root_main.c` uses architecture-specific `HV_VP_COUNTER_ROOT_DISPATCH_THREAD_BLOCKED` constants that correspond to indexes named here (`202` on x86_64, `95` on arm64) to detect root-scheduler blocked dispatch state.

## Risks
The array indexes are ABI-sensitive. A counter name at the wrong index would present misleading diagnostics and can break logic if an index is reused by code. The direct include style avoids separate linkage but makes accidental reuse risky; the guard prevents that. Architecture conditionals must track Hyper-V's stats layout exactly.

## Test/Build Signals
Build success requires inclusion from `mshv_debugfs.c` with `MSHV_DEBUGFS_C` defined. Architecture builds should validate that the conditional counter ranges compile on x86_64 and arm64. Runtime signals are readable debugfs stats files with names aligned to expected Hyper-V stats-page values.
