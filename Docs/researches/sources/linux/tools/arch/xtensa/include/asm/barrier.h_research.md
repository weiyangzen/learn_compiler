# Research: sources/linux/tools/arch/xtensa/include/asm/barrier.h

## Purpose
This tools-side Xtensa header provides memory-barrier macros copied from kernel architecture headers. It lets tools code compile with architecture-specific barrier definitions without depending directly on the full kernel include environment.

## Important APIs/Data Structures
The file exports three macros: `mb()`, `rmb()`, and `wmb()`. `mb()` emits Xtensa `memw` through volatile inline assembly with a `"memory"` clobber. `wmb()` aliases to `mb()`. `rmb()` aliases to `barrier()`, which is expected from a surrounding generic compiler/barrier header.

## Control Flow
There is no runtime control flow beyond macro expansion. Callers expand `mb()` and `wmb()` into a hardware memory wait instruction, while `rmb()` expands to a compiler barrier.

## Dependencies
The header depends on an Xtensa compiler/assembler accepting the `memw` instruction. It also depends on a definition of `barrier()` from generic tools or Linux headers before `rmb()` is used.

## Integration Points
It is included by tools code built for or analyzing Xtensa targets when Linux-style memory barriers are required. The include guard `_TOOLS_LINUX_XTENSA_SYSTEM_H` prevents duplicate definitions.

## Risks
The asymmetry between `rmb()` and `wmb()` is architecture policy; changing it can alter ordering assumptions. Because this is a copied tools header, drift from kernel architecture headers is a maintenance risk. Missing `barrier()` definitions will cause compile failures in consumers that call `rmb()`.

## Test/Build Signals
The main signal is successful tools compilation for Xtensa include paths. Assembly output can verify that `mb()` and `wmb()` emit `memw`. Header self-consistency is checked by including it in a small translation unit that uses all three macros.
