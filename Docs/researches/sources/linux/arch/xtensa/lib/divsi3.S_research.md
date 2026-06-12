# Research: sources/linux/arch/xtensa/lib/divsi3.S

**Purpose**
Implements signed 32-bit division when hardware division is absent or when the compiler expects a libcall wrapper.

**Important APIs/Data Structures**
- Entry/export `__divsi3`.
- Software-path dependencies on `do_abs` and `do_nsau` assembler macros.

**Control Flow**
If `XCHAL_HAVE_DIV32` is set, the helper uses the hardware `quos` instruction. Otherwise it computes absolute values, aligns divisor and dividend by leading-zero counts, performs a subtract-and-shift quotient loop, reapplies the sign, and emits an illegal instruction plus `"DIV0"` marker on divide-by-zero.

**Dependencies**
- Xtensa ISA divide or fallback macro support from `asm/asmmacro.h`/`asm/core.h`.

**Integration Points**
- The trap handler in `kernel/traps.c` knows how to recognize the `DIV0` marker and convert the illegal instruction into divide-by-zero semantics.
- Linked from the Xtensa support library for compiler-emitted signed division libcalls.

**Risks**
- The software path couples tightly to trap-side divide-by-zero detection via exact instruction encoding and adjacent marker bytes.
- Algorithmic bugs only show up on no-divide hardware or on codegen paths that choose the helper.

**Test/Build Signals**
- Build signal: exported support routine `__divsi3`.
- Runtime signal: divide-by-zero becomes a trap recognized by `traps.c`; other bugs surface as incorrect arithmetic.
