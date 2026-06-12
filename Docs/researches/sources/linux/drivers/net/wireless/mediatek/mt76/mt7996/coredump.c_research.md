# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/coredump.c

## Purpose
This file implements MT7996 firmware crash-dump support, including optional firmware memory dump buffering, firmware state/stack capture, coredump object construction, submission to Linux devcoredump, and allocation/free of crash data.

## Important APIs/Data Structures
Important APIs are `mt7996_coredump_get_mem_layout()`, `mt7996_coredump_new()`, `mt7996_coredump_submit()`, `mt7996_coredump_register()`, and `mt7996_coredump_unregister()`. It defines the module parameter `coredump_memdump` and the MT7996 memory-region table for ULM/SRAM/CRAM ranges.

## Control Flow
Registration allocates `crash_data` and, if memory dumps are enabled, calculates layout size and allocates a memory-dump buffer. New dump creation requires `dump_mutex`, optionally waits for firmware dump state, generates a GUID, and records a timestamp. Dump build allocates a vmalloc buffer, copies metadata including kernel/firmware/device ID, reads firmware assert count to mark normal vs exception, captures current PC plus PC/LR stack logs, and appends optional memory content. Submit passes the final buffer to `dev_coredumpv()`.

## Dependencies
It depends on `CONFIG_DEV_COREDUMP`, Linux devcoredump, GUID/time/UTS helpers, MT7996 register definitions, mt76 register access, and `mt7996_dev` crash-data fields.

## Integration Points
Crash handling code elsewhere should call `mt7996_coredump_new()` under `dump_mutex`, fill optional memory buffers, then call `mt7996_coredump_submit()`. Kconfig/Makefile include this file only when coredump support is enabled.

## Risks
Memory dump mode can allocate large vmalloc buffers. Stack capture manipulates exception PC/LR recording when not already in exception mode, so register ordering matters. `mt7996_coredump_register()` returns early without freeing `crash_data` when no memory layout exists, which is intentional but worth preserving carefully.

## Test/Build Signals
Build signal is `CONFIG_DEV_COREDUMP` inclusion. Runtime signals include non-null crash data, created devcoredump files after firmware assert, valid GUID/timestamp/fw_state fields, and no vmalloc leaks after unregister.
