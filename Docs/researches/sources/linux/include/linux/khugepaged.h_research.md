# Research: sources/linux/include/linux/khugepaged.h

## Purpose
This header declares the khugepaged interface for transparent hugepage background collapse management and provides no-op stubs when THP is disabled.

## Important APIs/Data Structures
Exports include `khugepaged_max_ptes_none`, `khugepaged_attr_group`, `khugepaged_init()`, `khugepaged_destroy()`, `start_stop_khugepaged()`, `__khugepaged_enter()`, `__khugepaged_exit()`, `khugepaged_enter_vma()`, `khugepaged_min_free_kbytes_update()`, `current_is_khugepaged()`, and `collapse_pte_mapped_thp()`. Inline helpers `khugepaged_fork()` and `khugepaged_exit()` gate calls on `MMF_VM_HUGEPAGE`.

## Control Flow
THP-enabled process or VMA events call enter/exit helpers so khugepaged can scan eligible memory. Fork propagates merge eligibility from old mm to new mm. Exit removes eligible mms. Collapse helpers convert suitable PTE-mapped THPs.

## Dependencies
The header depends on memory-management types from `linux/mm.h`, `CONFIG_TRANSPARENT_HUGEPAGE`, VMA flags, and mm flags.

## Integration Points
It integrates THP policy, sysfs attributes, process fork/exit paths, memory hot/min-free updates, and page-table collapse code.

## Risks
Incorrect mm flag checks can enqueue or remove the wrong address space. Collapse code is sensitive to page-table locking and install decisions. Disabled builds silently no-op, so callers must not rely on side effects unless THP is configured.

## Test/Build Signals
Build with THP enabled and disabled. Runtime tests should cover fork/exit propagation, VMA entry, khugepaged sysfs exposure, min-free updates, and PTE-mapped THP collapse behavior.
