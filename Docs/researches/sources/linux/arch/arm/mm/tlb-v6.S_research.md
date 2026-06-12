# Research: sources/linux/arch/arm/mm/tlb-v6.S

## Purpose
This file implements ARMv6 TLB range invalidation for split Harvard-style I/D TLB systems, with ASID-aware user invalidation and separate kernel invalidation.

## Important APIs/Data Structures
- Exports `v6wbi_flush_user_tlb_range` and `v6wbi_flush_kern_tlb_range`.
- Uses `mmid` and `asid` helper macros to derive the address-space ID from `vm_mm->context.id` and combine it with the page-aligned MVA.
- The file defines `HARVARD_TLB`, selecting separate I and D CP15 invalidation sequences.

## Control Flow
- User-range flushing computes the active ASID-bearing MVA, drains the write buffer, aligns start/end to pages, and invalidates D entries for every page, plus I entries when `VM_EXEC` is set.
- Kernel-range flushing performs the same address alignment without ASID composition and invalidates both I and D entries for each page.
- Both functions end with data-synchronization barriers, and the kernel path also issues an instruction-side prefetch flush.

## Dependencies
- Depends on ARMv6 architecture support, `<asm/page.h>`, `<asm/tlbflush.h>`, and `proc-macros.S`.
- Integrated only when the ARMv6 TLB backend is selected.

## Integration Points
- Registered as `v6wbi_tlb_fns` in [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c).
- Higher-level ARM MM code relies on these helpers for fine-grained TLB invalidation on v6 systems.

## Risks
- ASID composition is central; if the context-id encoding changes, user flushes could miss entries or flush the wrong address space.
- The Harvard-TLB assumption is encoded directly in the CP15 operations.
- Range alignment and exclusivity of `end` must remain correct.

## Test/Build Signals
- Successful ARMv6 assembly is the main build signal.
- Runtime validation is correct process-local and kernel-global TLB invalidation with executable mappings behaving correctly.
- No direct tests are included.

