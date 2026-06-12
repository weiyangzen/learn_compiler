# Research: sources/linux/arch/xtensa/lib/modsi3.S

**Purpose**
Implements signed 32-bit remainder in software or via hardware remainder support.

**Important APIs/Data Structures**
- Entry/export `__modsi3`.
- Fallback lookup object `__nsau_data` when hardware NSA is absent.

**Control Flow**
Hardware configurations use `rems`. Otherwise the code mirrors software division: compute absolute operands, align divisor, subtract-and-shift until the remainder remains, reapply the dividend sign, and use the illegal-instruction `DIV0` marker for divide-by-zero. When `XCHAL_HAVE_NSA` is absent it emits the lookup table used by `do_nsau` support macros.

**Dependencies**
- Xtensa divide/remainder or fallback bit-scan macros and optional rodata table support.

**Integration Points**
- Pairs conceptually with `divsi3.S` and shares the trap-side divide-by-zero marker convention in `kernel/traps.c`.

**Risks**
- Remainder semantics for negative dividends rely on manual sign repair.
- The embedded `__nsau_data` table is another hidden dependency for software arithmetic on reduced ISA variants.

**Test/Build Signals**
- Build signal: exported `__modsi3` and optional `__nsau_data` object in the final image.
- Runtime signal: bugs appear as wrong modulo results or divide-by-zero trap handling.
