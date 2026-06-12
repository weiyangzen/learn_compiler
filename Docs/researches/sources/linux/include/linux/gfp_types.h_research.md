# Research: sources/linux/include/linux/gfp_types.h

## Purpose
This header defines the bit layout and standard combinations for GFP allocation flags. It documents the semantics for zone selection, mobility, reclaim behavior, emergency reserves, warning/failure policy, zeroing, KASAN tagging, accounting, and common allocation contexts.

## Important APIs/Data Structures
The internal `___GFP_*_BIT` enum assigns bit positions. Raw `___GFP_*` masks are converted to typed `gfp_t` flags such as `__GFP_DMA`, `__GFP_MOVABLE`, `__GFP_RECLAIM`, `__GFP_NOFAIL`, `__GFP_ZERO`, `__GFP_ACCOUNT`, and KASAN/lockdep flags. `GFP_ZONEMASK`, `__GFP_BITS_SHIFT`, and `__GFP_BITS_MASK` bound valid flags. Standard combinations include `GFP_ATOMIC`, `GFP_KERNEL`, `GFP_KERNEL_ACCOUNT`, `GFP_NOWAIT`, `GFP_NOIO`, `GFP_NOFS`, `GFP_USER`, `GFP_DMA`, `GFP_DMA32`, `GFP_HIGHUSER`, `GFP_HIGHUSER_MOVABLE`, and transparent hugepage masks.

## Control Flow
This header has no runtime control flow except preprocessor selection for KASAN hardware tags and lockdep. The flag definitions are consumed by allocator code to decide zones, reclaim, warnings, and accounting.

## Dependencies
It depends on `linux/bits.h` and the `gfp_t` typedef from core types.

## Integration Points
All allocation APIs interpret these flags. Tracepoints and perf tooling must be updated when the bit layout changes, as called out by the header comment.

## Risks
Changing bit order is high risk because tracing and tooling mirror these definitions. Misusing combinations such as `__GFP_NOFAIL` in non-sleepable contexts or direct `GFP_DMA` use can cause stalls or memory pressure issues.

## Test/Build Signals
Build with KASAN HW tags and lockdep toggled. Runtime signals include allocator context tests for atomic, noio, nofs, kernel, user, highuser movable, and THP allocations, plus trace/perf flag decoding consistency.
