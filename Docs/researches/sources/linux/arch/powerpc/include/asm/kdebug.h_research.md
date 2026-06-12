# Research: sources/linux/arch/powerpc/include/asm/kdebug.h

## Purpose
Defines the small PowerPC-specific set of die reasons used by low-level debug and fault-notification code.

## Important APIs/Data Structures
- `enum die_val` includes `DIE_OOPS`, `DIE_IABR_MATCH`, `DIE_DABR_MATCH`, `DIE_BPT`, and `DIE_SSTEP`.

## Control Flow
- Fault/debug handling code uses these enumerators when reporting or dispatching die events.

## Dependencies
- Kernel-only consumers, typically die notifier or debug-exception code.

## Integration Points
- Used by breakpoint, single-step, and oops handling paths that need PowerPC-specific die reasons.

## Risks
- Although tiny, these values are ABI-like within notifier paths and should stay stable.

## Test/Build Signals
- Compile-time coverage is trivial.
- Runtime signals show up through die notifier behavior or debug exception reporting.
