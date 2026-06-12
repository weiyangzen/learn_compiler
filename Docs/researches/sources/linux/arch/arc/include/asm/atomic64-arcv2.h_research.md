# Research: sources/linux/arch/arc/include/asm/atomic64-arcv2.h

## Purpose
Declares the ARC architecture interface built around `arch_atomic64_read`, `arch_atomic64_set`, `ATOMIC64_INIT`, and `ATOMIC64_OP`.

## Important APIs/Data Structures
- Inline or declared helpers such as `arch_atomic64_read`, `arch_atomic64_set`, `__arch_cmpxchg64_relaxed`, `arch_atomic64_xchg`, and `arch_atomic64_dec_if_positive`: entry points consumed by ARC low-level code.
- Macros/constants such as `ATOMIC64_INIT`, `ATOMIC64_OP`, `ATOMIC64_OP_RETURN`, `arch_atomic64_add_return_relaxed`, `arch_atomic64_sub_return_relaxed`, and `ATOMIC64_FETCH_OP`: compile-time contract exported by this header.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- This file is mostly self-contained within the architecture subtree and depends mainly on the standard Alpha/ARC low-level environment.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `arch_atomic64_read`, `arch_atomic64_set`, `__arch_cmpxchg64_relaxed`, `ATOMIC64_INIT`, `ATOMIC64_OP`, and `ATOMIC64_OP_RETURN`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
