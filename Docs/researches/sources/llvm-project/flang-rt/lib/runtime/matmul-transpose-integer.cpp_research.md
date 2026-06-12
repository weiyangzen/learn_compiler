# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-transpose-integer.cpp

## Purpose
`matmul-transpose-integer.cpp` instantiates fused `MATMUL-TRANSPOSE` entry points for standard integer and logical operand pairs.

## Important APIs/Data Structures
- `FOREACH_MATMUL_INTEGER_PAIR(macro)`: integer kind pair table for kinds 1, 2, 4, and 8.
- `FOREACH_MATMUL_LOGICAL_PAIR(macro)`: logical kind pair table for kinds 1, 2, 4, and 8.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` from `matmul-transpose.h`.

## Control Flow
The file includes the fused transpose header, expands integer and logical pair tables for allocating symbols, then expands them again for direct-result symbols. The shared header supplies validation and multiplication logic.

## Dependencies
This file depends on `matmul-transpose.h`. It has no local data processing beyond macro expansion.

## Integration Points
Compiler lowering of `MATMUL(TRANSPOSE(x), y)` for integer or logical operands can link to these generated fused symbols.

## Risks
The same manual table maintenance risks as ordinary MATMUL apply. Logical fused transpose must preserve logical OR-of-AND semantics from the shared header. Missing instantiations cause link failures.

## Test/Build Signals
Tests should compare fused results with explicit transpose plus ordinary MATMUL for integer and logical kind combinations, including direct-result variants.
