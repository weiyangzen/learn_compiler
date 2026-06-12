# Research: sources/linux/arch/xtensa/lib/umodsi3.S

**Purpose**
Provides unsigned 32-bit remainder via hardware or software fallback.

**Important APIs/Data Structures**
- Entry/export `__umodsi3`.

**Control Flow**
Hardware configurations use `remu`. The fallback aligns the divisor, subtracts until only the remainder remains, handles small-divisor shortcuts, and emits `DIV0` marker bytes on divide-by-zero.

**Dependencies**
- Xtensa remainder or fallback shift/scan macros.

**Integration Points**
- Pairs with `udivsi3.S` and relies on the same trap-side divide-by-zero recognition in `kernel/traps.c`.

**Risks**
- Software-only edge paths may be under-tested on newer Xtensa variants with native divide support.
- The divide-by-zero path is intentionally an illegal instruction rather than a direct branch to C.

**Test/Build Signals**
- Build signal: exported helper `__umodsi3`.
- Runtime signal: wrong modulo results or trap behavior if broken.
