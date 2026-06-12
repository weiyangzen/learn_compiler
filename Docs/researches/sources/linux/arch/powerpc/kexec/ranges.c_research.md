# Research: sources/linux/arch/powerpc/kexec/ranges.c

## Purpose
This file builds and edits `struct crash_mem` range lists for PowerPC kexec and crash dump flows. It is the architecture-specific policy layer that decides which physical memory ranges are reserved, excluded, usable to a kdump kernel, or exported in an elfcore after a crash.

## Important APIs/data structures
`struct crash_mem` and its `ranges[]` array are the core data structure. Public helpers include `realloc_mem_ranges()`, `add_mem_range()`, `sort_memory_ranges()`, `get_reserved_memory_ranges()`, `get_exclude_memory_ranges()`, `get_usable_memory_ranges()`, `get_crash_memory_ranges()`, and `remove_mem_range()`. Internal helpers such as `add_tce_mem_ranges()`, `add_initrd_mem_range()`, `add_htab_mem_range()`, `add_rtas_mem_range()`, and `add_opal_mem_range()` pull firmware- or boot-derived exclusions into those lists.

## Control flow
The file follows a repeated pattern: gather ranges from firmware or global crash state, append or merge them into a `crash_mem` buffer, then optionally sort and merge the final list. `get_exclude_memory_ranges()` and `get_reserved_memory_ranges()` aggregate disjoint sources and finish with sorted output. `get_crash_memory_ranges()` starts from all memblock ranges, removes crashkernel and crash CMA areas, re-adds RTAS/OPAL plus the backup area, and then sorts without merging away the dedicated backup segment. `remove_mem_range()` handles exact delete, edge trimming, or middle splitting.

## Dependencies
The code depends on generic kexec/crash infrastructure from `<linux/kexec.h>` and `<linux/crash_core.h>`, device-tree accessors from `<linux/of.h>`, and PowerPC crash definitions from `<asm/kexec_ranges.h>` and `<asm/crashdump-ppc64.h>`. It also consumes global boot and firmware state such as `saved_command_line`, `of_chosen`, `crashk_res`, `crashk_cma_ranges`, `htab_address`, and `_end`.

## Integration points
Other PowerPC kexec code calls these helpers to decide where kexec images may be loaded and which memory segments appear in a vmcore. Firmware-described `/rtas`, `/ibm,opal`, PCI TCE properties, and `/reserved-ranges` directly shape the output lists. The file also bridges kernel crash metadata with memblock enumeration through `for_each_mem_range()`.

## Risks
Range correctness is highly sensitive to off-by-one handling because the file stores inclusive end addresses while most inputs are base plus size. Missing a reserved firmware area or crash CMA carveout can corrupt the crashing kernel or the new kernel. The merge logic assumes sorted input and can collapse adjacent entries, so callers relying on preserved segmentation must be deliberate, as shown by the backup-region special case.

## Test/build signals
The file is compiled only when `CONFIG_KEXEC_FILE` or `CONFIG_CRASH_DUMP` is enabled, with some paths gated further by `CONFIG_PPC_64S_HASH_MMU`. Useful signals are successful builds across those config combinations and runtime validation that generated exclude/crash lists contain RTAS, OPAL, TCE, initrd, kernel, and crashkernel ranges in the expected order. Debug output via `pr_debug()` and the explicit error paths in `get_*_ranges()` are the main built-in diagnostics.
