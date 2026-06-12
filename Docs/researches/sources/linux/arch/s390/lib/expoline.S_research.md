# Research: sources/linux/arch/s390/lib/expoline.S

## Purpose
This assembly file emits external expoline branch thunks for all general-purpose registers, supporting speculative-execution mitigation on s390 when external expoline objects are requested.

## Important APIs/Data Structures
The file is macro-driven: `GEN_ALL_BR_THUNK_EXTERN` iterates over registers `%r1` through `%r15` and expands `GEN_BR_THUNK_EXTERN` from `<asm/nospec-insn.h>`.

## Control Flow
There is no ordinary control flow in the source; build-time macro expansion generates a family of thunk symbols used elsewhere for safe indirect branching.

## Dependencies
It depends entirely on the nospec instruction macro definitions and the linker-visible symbol conventions from `<linux/linkage.h>`.

## Integration Points
The local Makefile includes this object only under `CONFIG_EXPOLINE_EXTERN`. The generated thunk symbols integrate with speculative-execution mitigation paths in the wider s390 codebase.

## Risks
Because the implementation is pure macro expansion, most risk lies in mismatches with the mitigation ABI expected by callers or with the definitions in `nospec-insn.h`.

## Test/Build Signals
Build-time symbol generation is the primary signal. Runtime relevance appears when expoline mitigations are enabled and indirect branch sites resolve against these thunks.
