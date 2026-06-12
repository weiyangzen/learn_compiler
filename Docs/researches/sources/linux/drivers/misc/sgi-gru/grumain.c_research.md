# Research: sources/linux/drivers/misc/sgi-gru/grumain.c

## Purpose

This file manages GRU driver tables, ASID assignment, context resource allocation, context load/unload, context stealing, and GRU fault handling. It is the core lifecycle manager that maps a user or kernel GTS onto a physical GRU chiplet context.

## Important APIs/Data Structures

- `gru_options` controls driver tracing/statistics, and `grudev` is the debug device pointer.
- ASID helpers `gru_assign_asid()`, `gru_reset_asid_limit()`, and `gru_wrap_asid()` coordinate GRU TLB address-space identifiers.
- Resource helpers `gru_reserve_cb_resources()` and `gru_reserve_ds_resources()` allocate CBR/DSR allocation units from `struct gru_state` bitmaps.
- GTS/VMA APIs include `gru_alloc_gts()`, `gru_alloc_vma_data()`, `gru_find_thread_state()`, `gru_alloc_thread_state()`, and `gts_drop()`.
- Context APIs include `gru_assign_gru_context()`, `gru_load_context()`, `gru_unload_context()`, `gru_update_cch()`, `gru_check_context_placement()`, `gru_steal_context()`, and `gru_fault()`.

## Control Flow

When userspace faults on a GRU GSEG, `gru_fault()` finds the thread's GTS from VMA private data, locks it, verifies placement, assigns a GRU context if needed, loads the context, and remaps the physical GRU GSEG into the VMA. If no resources are available it sleeps briefly and may steal an eligible context after a delay.

Context loading reserves CBR/DSR maps, assigns a context number, configures the CCH, assigns or reuses an ASID for user contexts, copies saved CB/CBE/DSR data into the GRU, starts the CCH, and leaves the context active. Unload reverses this: it unmaps user VMA pages, synchronizes interrupts, updates MM tracking, optionally saves context data, deallocates the CCH, frees resource maps, and drops GTS references.

ASID management increments by region count, flushes TLBs when ranges wrap or limits are reset, and tracks generation so stale unloaded GTS ASIDs are reassigned before reuse.

## Dependencies

The file depends on `grutables.h` for all core state structures and macros, `gruhandles.h` for CCH operations, UV topology helpers for blade/socket/core placement, and MMU notifier support through `gru_register_mmu_notifier()` and `gru_drop_mmu_notifier()` implemented in the TLB purge file.

## Integration Points

User mmap/fault paths rely on `gru_fault()` as the VM operation. Kernel services use `gru_alloc_gts()`, `gru_assign_gru_context()`, `gru_load_context()`, and `gru_unload_context()` to manage the per-blade kernel context. TLB purge code consumes GMS ASID maps populated here, and procfs status uses `gs_gts[]`, resource maps, and GTS fields to report live contexts.

## Risks

The lock model is delicate: GRU state maps are protected by `gs_lock`, ASID fields by `gs_asid_lock`, per-thread context transitions by `ts_ctxlock`, and kernel context stealing by blade semaphores. Context stealing intentionally uses trylocks out of normal order, so failure paths must leave state unchanged. Missing `zap_special_vma_range()` or refcount drops would leave stale mappings or leaked GTS objects. ASID wrap/reset mistakes can produce stale GRU TLB translations.

## Test/Build Signals

Build signals include successful references to VM fault return constants, UV helpers, CCH handle functions, and GRU state macros. Runtime signals include lazy GSEG mapping on user access, `gru_stats` counters for context assignment/load/steal/free, correct procfs `cch_status`/`gru_status` output, and TLB fault behavior that reuses or reassigns ASIDs as expected.
