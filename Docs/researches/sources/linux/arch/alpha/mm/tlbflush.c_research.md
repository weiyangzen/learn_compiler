# Research: sources/linux/arch/alpha/mm/tlbflush.c

## Purpose
Provides Alpha-specific TLB flush helpers that combine MM-context rollover with immediate per-address invalidation for migration and compaction paths.

## Important APIs/Data Structures
- `ipi_flush_mm_and_page`: function declared in this translation unit and part of the file's primary API surface.
- `migrate_flush_tlb_page`: function declared in this translation unit and part of the file's primary API surface.
- Macros/constants such as `asn_locked`: they shape the implementation details or calling contract.

## Control Flow
On UP, `migrate_flush_tlb_page()` flushes the active or inactive MM context and then issues `tbi()` for the faulting virtual address. On SMP, `on_each_cpu()` synchronously invokes `ipi_flush_mm_and_page()` so each CPU either reloads a fresh ASN for the active MM or invalidates stale context state before doing the per-VA invalidate. The tail path optionally zeros saved per-CPU MM contexts when `mm_users <= 1`.

## Dependencies
- Header dependencies: `linux/mm.h`, `linux/smp.h`, `linux/sched.h`, `asm/tlbflush.h`, `asm/pal.h`, and `asm/mmu_context.h`.
- Configuration coupling: `CONFIG_SMP`.

## Integration Points
This file extends the inline Alpha TLB API with a combined operation needed by page migration. It depends on PAL `tbi`, Alpha ASN bookkeeping, per-CPU execution context, and generic SMP rendezvous support.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- Error and corner-case paths are security- and stability-sensitive here: a bug can manifest as silent corruption, incorrect signal delivery, or hard crashes very early in boot or fault handling.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_SMP`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
