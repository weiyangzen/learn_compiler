# Research: sources/linux/tools/testing/selftests/rseq/rseq-mips.h

## Purpose
This MIPS header defines architecture-specific rseq signature encodings, barriers, and assembly helpers, then expands MIPS rseq primitive variants from `rseq-mips-bits.h`.

## Important APIs/Data Structures
Key macros include endian/ISA-dependent `RSEQ_SIG`, `sync`-based barriers, acquire/release helpers, rseq table and abort definitions, CPU/MM-CID comparison helpers, and comparison-failure labels. It emits CPU-ID, MM-CID, and CPU-ID-independent variants.

## Control Flow
Preprocessor branches choose the correct `break` instruction encoding for MIPS ISA and endian combinations. The template include sequence then generates the primitive functions.

## Dependencies
The file depends on MIPS assembler syntax, rseq common macros, `rseq-bits-template.h`, and `rseq-mips-bits.h`.

## Integration Points
Selected through `rseq.h` on MIPS, it provides the primitive layer used by the rseq tests and local library consumers.

## Risks
The `RSEQ_SIG` encoding is highly sensitive to ISA mode and byte order. Barrier strength and branch-delay behavior in the assembly macros must remain compatible with the generated bits code.

## Test/Build Signals
MIPS build success checks the macro/assembler contract. Runtime success is observed through the shared rseq primitive tests.
