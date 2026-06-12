# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-integer.cpp

## Purpose
`matmul-integer.cpp` instantiates ordinary `MATMUL` runtime entry points for integer-by-integer and logical-by-logical operands of standard kinds.

## Important APIs/Data Structures
- `FOREACH_MATMUL_INTEGER_PAIR(macro)`: enumerates integer kinds 1, 2, 4, and 8 for both operands.
- `FOREACH_MATMUL_LOGICAL_PAIR(macro)`: enumerates logical kinds 1, 2, 4, and 8 for both operands.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` from `matmul.h`: generate allocating and direct-result symbols.

## Control Flow
The file includes `matmul.h`, opens the runtime C ABI block, expands each operand-pair table once for allocating results and once for direct results, then closes the API group. All computation is supplied by the templates in `matmul.h`.

## Dependencies
This file depends entirely on `matmul.h` and the runtime entry-name/API macros it brings in. It has no local algorithm beyond macro expansion.

## Integration Points
Compiler lowering can resolve integer and logical MATMUL calls to the generated `Matmul...` and `MatmulDirect...` symbols. Logical instantiations exercise the logical semantics in the shared header.

## Risks
Adding or removing kind support requires updating the macro tables. Integer and logical tables are intentionally separate because logical MATMUL has different accumulation semantics. Missing an instantiation leads to link failures for the corresponding lowered intrinsic.

## Test/Build Signals
Build output should contain all 16 integer pair variants and all 16 logical pair variants, each in allocating and direct forms. Runtime tests should cover mixed integer kinds and logical truth-table behavior.
