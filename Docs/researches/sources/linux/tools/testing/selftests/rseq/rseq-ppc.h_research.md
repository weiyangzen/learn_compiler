# Research: sources/linux/tools/testing/selftests/rseq/rseq-ppc.h

## Purpose
This PowerPC header defines rseq signature, barriers, load/store mnemonics, table/abort macros, and template expansion for PPC rseq primitives.

## Important APIs/Data Structures
It defines `RSEQ_SIG`, `sync`/`lwsync` barriers, acquire/release helpers, 32-bit versus 64-bit load/store macros, rseq table metadata, CPU/MM-CID compare macros, and operation helpers using PPC registers.

## Control Flow
Compile-time branches choose 32-bit or 64-bit instruction forms. The header then includes `rseq-ppc-bits.h` repeatedly to emit CPU-ID, MM-CID, and CPU-ID-independent variants.

## Dependencies
It depends on PPC assembler syntax, condition register usage, common rseq macros, and `rseq-ppc-bits.h`.

## Integration Points
Selected by `rseq.h` on PPC, it supplies primitive implementations consumed by all rseq tests. It also pairs with `rseq-ppc-thread-pointer.h` for TLS offset calculation.

## Risks
Hard-coded registers and condition-register usage must match the bits header clobbers. Memory barrier choices are critical for release/acquire semantics.

## Test/Build Signals
PPC build success validates macro expansion and instruction selection. Runtime signal is passing the generic rseq selftests on PPC.
