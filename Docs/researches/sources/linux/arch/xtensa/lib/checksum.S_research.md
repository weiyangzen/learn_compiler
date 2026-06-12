# Research: sources/linux/arch/xtensa/lib/checksum.S

**Purpose**
Provides optimized IP/TCP/UDP checksum primitives, including optional copy-and-checksum in one pass.

**Important APIs/Data Structures**
- `csum_partial` and `csum_partial_copy_generic` exports.
- Macro `ONES_ADD` that folds two-complement addition into one’s-complement accumulation.

**Control Flow**
`csum_partial` selects fast loops based on buffer alignment, processes large aligned chunks, and falls back to 16-bit or byte assembly on misalignment. `csum_partial_copy_generic` combines aligned or semi-aligned loads/stores with the same accumulation logic and exception fixups for copy failures.

**Dependencies**
- Xtensa loop/alignment instructions, exception-table fixup support via `EX()` macros, and Linux networking checksum call sites.

**Integration Points**
- Consumed by the networking stack for packet checksum generation/verification and by copy-with-checksum paths.
- Misaligned or odd-address handling is designed for typical Xtensa networking alignment assumptions.

**Risks**
- The file explicitly warns that certain alignments are slow or assumed away; unexpected caller alignment patterns can trigger corner paths that are less battle-tested.
- Copy variant mixes fault recovery with arithmetic state, making partial-copy error semantics delicate.

**Test/Build Signals**
- Build signal: exported networking helper symbols.
- Runtime signal: bugs surface as packet corruption or checksum mismatches rather than architecture-specific logs.
