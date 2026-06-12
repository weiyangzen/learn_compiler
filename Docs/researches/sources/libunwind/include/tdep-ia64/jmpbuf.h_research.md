# Research: sources/libunwind/include/tdep-ia64/jmpbuf.h

## Purpose
Defines IA-64 jump-buffer slot indexes, including the backing-store pointer slot required by the architecture's register stack engine.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_BSP`, `JB_MASK_SAVED`, and `JB_MASK`.
- Comments note that both SP and BSP are observed by NPTL-related code.

## Control Flow
There is no executable code; the constants are used to index saved `jmp_buf` state.

## Dependencies
- Assumes a glibc-compatible IA-64 `jmp_buf` layout with explicit backing-store state.

## Integration Points
- Selected through `include/tdep/jmpbuf.h` for IA-64.
- Supports unwinding logic that must reconstruct both memory-stack and register-stack state after `setjmp`.

## Risks
- IA-64 unwind correctness is particularly sensitive to `JB_BSP`; wrong values break register-stack reconstruction, not just normal SP/IP recovery.

## Test/Build Signals
- Build signal: IA-64 code compiles with all required jump-buffer indexes defined.
- Runtime signal: unwinding across `setjmp` state restores both SP and BSP consistently.
