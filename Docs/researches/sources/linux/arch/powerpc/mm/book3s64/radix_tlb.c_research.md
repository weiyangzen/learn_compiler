# Research: sources/linux/arch/powerpc/mm/book3s64/radix_tlb.c

## Purpose
Implements radix-MMU TLB and page-walk-cache invalidation for 64-bit Book3S PowerPC. The file is the architecture backend behind local/global flushes for whole address spaces, single pages, ranges, kernel mappings, LPID-scoped invalidations, and KVM HV guest invalidation helpers.

## Important APIs and Data Structures
- `radix__tlbiel_all()`, `radix__flush_tlb_mm()`, `radix__flush_all_mm()`, `radix__flush_tlb_page()`, `radix__flush_tlb_range()`, `radix__tlb_flush()` are the main external entry points consumed by generic MM and hugepage code.
- Internal helpers wrap ISA operations: `__tlbiel_pid`, `__tlbie_pid`, `__tlbie_va`, `__tlbie_lpid`, `__tlbie_pid_lpid`, plus multicast structs like `struct tlbiel_pid`, `struct tlbiel_va`, and `struct tlbiel_va_range`.
- State comes from `mm->context.id`, `mm_cpumask(mm)`, `mm->context.copros`, static ceilings `tlb_single_page_flush_ceiling` / `tlb_local_single_page_flush_ceiling`, and `enum tlb_flush_type`.

## Control Flow
The file starts with raw TLBIE/TLBIEL encoders, then layers CPU-quirk fixups for POWER9 ERAT/STQ bugs. Higher-level flush paths decide between local-only, multicast, hypervisor-assisted (`pseries_rpt_invalidate()`), or full interconnect `tlbie` invalidation based on `flush_type_needed()`, MMU feature bits, and whether the target MM has lazy users or coprocessor users.

Range flushing escalates from per-page invalidation to full-PID invalidation once page-count thresholds are exceeded or when page-walk cache flushes are required. `radix__tlb_flush()` is the gather interface: it interprets `mmu_gather` state, distinguishes `fullmm` teardown from range invalidation, and falls back from unsupported page sizes to whole-MM flushes.

## Dependencies
Depends on PowerPC-specific ISA wrappers and feature detection from `<asm/tlb.h>`, `<asm/tlbflush.h>`, `<asm/ppc-opcode.h>`, `<asm/cputhreads.h>`, and `<asm/plpar_wrappers.h>`. It also relies on generic MM metadata from `<linux/mm.h>`, `<linux/mmu_context.h>`, hugepage integration, debugfs, SMP IPIs, and mmu notifier callbacks.

## Integration Points
This file is the radix implementation behind architecture TLB hooks used by page table teardown, mprotect/mremap, THP collapse flushes, hugetlb flush shims, and KVM HV guest LPID/PID invalidations. Exported symbols also expose LPID flush helpers to KVM and other Book3S HV code, while the debugfs late init hook exposes tuning knobs for flush thresholds.

## Risks
The code is hardware-quirk heavy: missing a `ptesync/tlbsync/isync` ordering edge or choosing the wrong `RIC` scope can leave stale TLB/PWC state behind. Correctness also depends on `mm_cpumask()` bookkeeping, lazy TLB shootdown trimming, and whether coprocessor users force escalation to global `tlbie`.

## Test and Build Signals
Signals include numerous `EXPORT_SYMBOL*` exports, a `late_initcall(create_tlb_single_page_flush_ceiling)`, and debugfs wiring for runtime inspection of thresholds. Build-time behavior is gated by `CONFIG_SMP`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HUGETLB_PAGE`, `CONFIG_KVM_BOOK3S_HV_POSSIBLE`, and radix-only feature bits.
