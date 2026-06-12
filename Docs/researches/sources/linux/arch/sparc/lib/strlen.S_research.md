# Research: sources/linux/arch/sparc/lib/strlen.S

## Purpose
Provides an optimized SPARC implementation of `strlen`, using byte alignment and word-at-a-time null-byte detection to reduce per-byte overhead.

## Important APIs/Data Structures
- Exported symbol: `strlen`.
- Constants `LO_MAGIC` and `HI_MAGIC` support 32-bit zero-byte detection in aligned words.
- Uses branch helper macros from `<asm/asm.h>` to abstract 32-bit SPARC branch forms.

## Control Flow
- The function preserves the original pointer, then byte-walks until the address becomes 4-byte aligned or an early NUL is found.
- Once aligned, it repeatedly loads 32-bit words and uses the subtract/and trick to detect candidate zero bytes.
- A refinement path checks each byte in the candidate word and returns the difference between the NUL position and the original pointer.
- Separate fast returns handle very short unaligned strings found in the prologue.

## Dependencies
- Includes `<linux/export.h>`, `<linux/linkage.h>`, and `<asm/asm.h>`.
- Depends on SPARC branch-delay behavior and 32-bit load semantics.

## Integration Points
- Supplies the architecture-optimized `strlen` used broadly across kernel string handling on SPARC.
- Exported for module linkage.

## Risks
- The word-at-a-time detection is performance-oriented and non-obvious; incorrect tweaks could break only on specific byte patterns.
- The mix of alignment fixups and branch macros makes control-flow auditing harder than in a C equivalent.

## Test/Build Signals
- Explicit `EXPORT_SYMBOL(strlen)` indicates general kernel reuse.
- Correctness depends on both short-string edge cases and aligned long-string scans, so coverage should include both.
