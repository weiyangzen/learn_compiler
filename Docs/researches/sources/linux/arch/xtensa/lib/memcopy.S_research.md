# Research: sources/linux/arch/xtensa/lib/memcopy.S

**Purpose**
Implements high-performance Xtensa `memcpy` and `memmove`, with aligned fast paths, unaligned shift-copy paths, and backward-copy overlap handling.

**Important APIs/Data Structures**
- Exports `__memcpy`/`memcpy` and `__memmove`/`memmove`.
- Alignment-specific internal labels for forward/backward copy variants.
- `SIM_CHECKS_ALIGNMENT` knob documenting ISS alignment caveats.

**Control Flow**
`__memcpy` first aligns the destination, then chooses between aligned word-copy loops and unaligned-source shift-copy loops, finishing with 8/4/2/1-byte tails. `__memmove` checks overlap and either reuses forward-copy logic or mirrors it with backward-copy alignment and loop bodies. The code special-cases short copies with byte loops and keeps IRAM/IROM handling noted as future work.

**Dependencies**
- Xtensa loop, shift-source, and alignment macros.
- Weak symbol aliases so the assembly can provide libc-style names.

**Integration Points**
- Fundamental runtime helper used broadly across kernel code and by other Xtensa assembly helpers.
- Overlap-safe `memmove` behavior matters for generic kernel memory operations.

**Risks**
- This code is performance-sensitive and highly branched; rare alignment/overlap paths can rot unnoticed.
- Comments note missing IRAM/IROM-specific handling and simulator-specific alignment concerns.
- Any fault in these primitives corrupts arbitrary memory across the kernel.

**Test/Build Signals**
- Build signal: always linked through the Xtensa lib Makefile and exports standard memory routine symbols.
- Runtime signal: no dedicated diagnostics; bugs manifest as widespread memory corruption or copy regressions.
