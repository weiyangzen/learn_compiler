# Research: sources/linux/arch/powerpc/lib/restart_table.c

## Purpose
This file implements simple search helpers over linker-defined restart-related tables used by low-level PowerPC interrupt and recovery paths.

## Important APIs/Data Structures
The key data structures are `struct soft_mask_table_entry` and `struct restart_table_entry`, plus the linker-defined arrays `__start___soft_mask_table` / `__stop___soft_mask_table` and `__start___restart_table` / `__stop___restart_table`. Public APIs are `search_kernel_soft_mask_table()` and `search_kernel_restart_table()`.

## Control Flow
Both functions perform linear scans over their respective linker ranges. `search_kernel_soft_mask_table()` returns `true` when the queried address falls within any `[start, end)` region. `search_kernel_restart_table()` returns the corresponding `fixup` address for the first restart-table entry that covers the queried address, or `0` if none match. Both symbols are marked `NOKPROBE_SYMBOL`.

## Dependencies
It depends on interrupt-related architecture declarations and kprobe annotations. The real content of the tables is supplied elsewhere by linker sections.

## Integration Points
The makefile comment notes that this object can run in the NMI path and sometimes in real mode. It serves low-level interrupt/restart logic that needs a minimal, probe-safe lookup helper.

## Risks
The implementation is intentionally simple and linear, so correctness depends almost entirely on the integrity and ordering of the linker-generated tables. Because the code may run in constrained contexts, instrumentation is unsafe.

## Test/Build Signals
The makefile disables KASAN for `restart_table.o` specifically because of NMI/real-mode use. The `NOKPROBE_SYMBOL` annotations reinforce that this is low-level infrastructure.
