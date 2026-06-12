# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/chkstk.S

**Purpose:** Implements Windows ARM stack probing helper for large stack allocations.
**Important APIs/data structures:** Exports `__chkstk`; receives requested stack size in `r4` as 4-byte units, uses `r12` for probe address, and preserves `r5`/`r6`.
**Control flow:** Converts units to bytes, walks downward by 4096-byte pages from `sp`, loads from each page to fault in guard pages, restores temporaries, and returns without modifying `sp`.
**Dependencies:** Includes `../assembly.h`.
**Integration points:** Called by compiler-generated prologues before stack pointer subtraction.
**Risks:** Unit mismatch or failing to preserve registers would break function prologues.
**Test/build signals:** Windows ARM ABI tests should verify stack growth and preserved registers.
