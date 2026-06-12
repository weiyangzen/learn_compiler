# Research: sources/linux/arch/alpha/include/asm/tlbflush.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `tlbflush.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `ev5_flush_tlb_current, ev5_flush_tlb_current_page, flush_tlb, flush_tlb_other, flush_tlb_all, flush_tlb_mm, flush_tlb_page, flush_tlb_range`.
- Important data structures: `vm_area_struct, mm_struct`.
- Important macros/constants: `_ALPHA_TLBFLUSH_H, __EXTERN_INLINE, __MMU_EXTERN_INLINE, flush_tlb_current, flush_tlb_current_page`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `ev5_flush_tlb_current, ev5_flush_tlb_current_page, flush_tlb, flush_tlb_other` and the logic expands at compile time.
- Macro definitions such as `_ALPHA_TLBFLUSH_H, __EXTERN_INLINE, __MMU_EXTERN_INLINE, flush_tlb_current` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `linux/mm.h`.
- Includes `linux/sched.h`.
- Includes `asm/compiler.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ALPHA_TLBFLUSH_H, __EXTERN_INLINE, __MMU_EXTERN_INLINE`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
