# Research: sources/linux/arch/xtensa/lib/mulsi3.S

**Purpose**
Provides 32-bit multiplication across several Xtensa hardware capability levels, including pure software fallback when no multiply unit exists.

**Important APIs/Data Structures**
- Entry/export `__mulsi3`.
- Internal macros `do_addx2/4/8` used by the software multiply loop.

**Control Flow**
The helper selects the best available implementation: direct `mull`, 16-bit partial products, MAC16 accumulation, or a fully software bit-serial loop that normalizes signs, chooses the smaller multiplier, and accumulates using addx-style shifts. The software path is partially unrolled for better throughput.

**Dependencies**
- Xtensa multiply capability macros and addx support.

**Integration Points**
- Compiler runtime helper used anywhere the toolchain lowers multiplication to a libcall.
- Also conceptually related to the wider multiply logic in `umulsidi3.S`.

**Risks**
- Many capability-specific branches mean uncommon hardware profiles may see less coverage.
- The software path’s sign and operand-swapping logic is compact but nontrivial to audit.

**Test/Build Signals**
- Build signal: exported support routine `__mulsi3`.
- Runtime signal: arithmetic errors only observable through callers.
