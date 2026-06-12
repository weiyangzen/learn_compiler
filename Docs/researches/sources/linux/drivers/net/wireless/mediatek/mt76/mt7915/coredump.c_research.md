# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/coredump.c

## Purpose
This file implements devcoredump capture for MT7915-family firmware crashes. It records firmware exception state, trace indices, scheduler/IRQ/task/context information, call stack, and optionally firmware memory regions into a packed dump submitted through the kernel devcoredump API.

## Important APIs/data structures
- Runtime module parameter `coredump_memdump` enables optional firmware memory capture.
- `mt7915_mem_regions[]`, `mt7916_mem_regions[]`, and `mt798x_mem_regions[]` define chip-specific memory layouts.
- `mt7915_coredump_get_mem_layout()` selects a memory layout by `mt76_chip()`.
- `mt7915_coredump_new()` creates a fresh GUID/timestamp under `dev->dump_mutex`.
- `mt7915_coredump_submit()` builds and submits a `struct mt7915_coredump` with `dev_coredumpv()`.
- `mt7915_coredump_register()` and `mt7915_coredump_unregister()` allocate/free crash-data and optional memory buffers.

## Control flow
Registration allocates `dev->coredump.crash_data` and, if memory dumping is requested, computes the total region/header size and allocates a memdump buffer. During a crash, `mt7915_coredump_new()` stamps the crash data. Submission allocates a vmalloc buffer sized for the fixed dump plus optional memory dump, fills text metadata, GUID/time/device/firmware state, reads firmware trace/task/context/stack registers, copies pre-collected memory content if enabled, unlocks, and hands the buffer to devcoredump ownership.

## Dependencies
It includes `linux/devcoredump.h`, kernel/type/uts headers, and `coredump.h`. It depends on mt76 register access, chip-identification helpers, `mt7915_memcpy_fromio()`, `dev->dump_mutex`, `dev->coredump.crash_data`, and firmware exception register definitions from the MT7915 register headers included transitively.

## Integration points
`init.c` calls `mt7915_coredump_register()` during device registration and unregisters during removal. `mac.c` reset/dump work calls coredump creation/submission around firmware reset handling. `Makefile` links this file only when `CONFIG_DEV_COREDUMP` is enabled, with stubs in `coredump.h` otherwise.

## Risks
Memory dumping can allocate large vmalloc buffers and is intentionally off by default. Several register layouts differ between MT7915 and later chips; wrong chip selection corrupts trace interpretation. `mt7915_coredump_unregister()` assumes `dev->coredump.crash_data` is valid, so registration and unregister paths must remain paired. Dump building reads live firmware registers, so concurrent reset sequencing must hold `dump_mutex` consistently.

## Test/build signals
Build coverage requires `CONFIG_DEV_COREDUMP=y/m`. Runtime signals include successful creation of `/sys/class/devcoredump` entries after firmware crashes, correct magic string `mt76-crash-dump`, populated firmware/kernel/device fields, no vmalloc failures, and optional memory sections only when `coredump_memdump=1`.
