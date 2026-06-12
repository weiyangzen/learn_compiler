# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-extypes-int16.cpp

## Purpose
`matmul-extypes-int16.cpp` conditionally instantiates ordinary `MATMUL` for 128-bit integer and unsigned operands and their interactions with real and complex operands.

## Important APIs/Data Structures
- Guard: `defined __SIZEOF_INT128__ && !AVOID_NATIVE_UINT128_T`.
- Additional guards for `HAS_FLOAT80` and `HAS_LDBL128 || HAS_FLOAT128`.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` for allocating and direct forms.

## Control Flow
When native 128-bit integer support is available, the file emits combinations involving `Integer,16` and `Unsigned,16` with standard integer, real, and complex kinds. It conditionally adds interactions with REAL/COMPLEX(10) and REAL/COMPLEX(16) when those floating-point kinds exist.

## Dependencies
The file depends on `matmul.h` for all generated function definitions and target feature macros.

## Integration Points
This source provides link symbols for front-end lowering of extended integer MATMUL cases. It complements the standard-kind integer, real, and complex instantiation files.

## Risks
Target guards must match the compiler's kind availability. If the front end lowers an Int16 combination when this file did not instantiate it, linking fails. Cross-kind result typing is delegated to `GetResultType`, so changes there affect all emitted symbols.

## Test/Build Signals
Builds with and without native `__int128` should respectively include or omit these symbols. Extended-kind tests should cover Int16/Unsigned16 with standard and available extended real/complex operands.
