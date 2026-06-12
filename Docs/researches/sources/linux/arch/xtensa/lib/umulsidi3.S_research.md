# Research: sources/linux/arch/xtensa/lib/umulsidi3.S

**Purpose**
Implements 32x32 to 64-bit unsigned multiplication across multiple Xtensa multiply capability levels, including a helper path for no-multiply CPUs.

**Important APIs/Data Structures**
- Entry/export `__umulsidi3`.
- Capability macros and internal helper `.Lmul_mulsi3` for software partial products on no-multiply targets.

**Control Flow**
The routine first uses the best direct hardware path available (`muluh`/`mull` where possible). Otherwise it decomposes operands into 16-bit halves, computes four partial products with hardware or software helpers, accumulates carries into the high word, and returns the 64-bit product in ABI-defined registers. On no-multiply targets it also includes a miniature multiplication helper callable under both CALL0 and windowed ABIs.

**Dependencies**
- Xtensa multiply capability macros, ABI save/restore helpers, and optional addx instructions.

**Integration Points**
- Compiler runtime helper for widened multiply operations, and a more elaborate sibling of `mulsi3.S`.

**Risks**
- The file contains multiple ABI- and hardware-specific sub-algorithms, increasing maintenance burden substantially.
- Manual carry propagation and partial-product recombination are correct only if every register convention branch stays synchronized.

**Test/Build Signals**
- Build signal: exported helper symbol `__umulsidi3`.
- Runtime signal: errors appear as bad 64-bit arithmetic on affected hardware/compiler paths.
