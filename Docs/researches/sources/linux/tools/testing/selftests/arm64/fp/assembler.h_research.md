# Research: sources/linux/tools/testing/selftests/arm64/fp/assembler.h

## Purpose
This assembly header provides macro utilities for arm64 FP/SVE/SME assembly tests.

## Important APIs/Data Structures
It defines recursive `_for`/`__for` macros for unrolled register loops, `function`/`endfunction`, `define_accessor`, a `puts` literal-string macro, and constants/macros for enabling guarded control stack status through `prctl`.

## Control Flow
Assembly tests use these macros at assembly time to generate repetitive code, function symbols, accessor jump tables, literal-string output calls, and optional GCS enabling code.

## Dependencies
It depends on GNU assembler macro support and `__NR_prctl` being defined by including syscall headers before using `enable_gcs`.

## Integration Points
Included by FP assembly files such as `asm-utils.S` and `fp-pidbench.S`.

## Risks
Recursive macro expansion can be difficult to debug. Generated accessor tables assume direct branch targets and fixed instruction sizes.

## Test/Build Signals
Assembler errors usually point to macro misuse or missing syscall constants. Runtime failures in generated accessor paths may originate from `define_accessor`.
