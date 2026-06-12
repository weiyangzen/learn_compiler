# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-real.cpp

## Purpose
`matmul-real.cpp` instantiates ordinary `MATMUL` for real-involving standard-kind combinations: integer/unsigned with real, real with integer/unsigned, and real with real.

## Important APIs/Data Structures
- `FOREACH_MATMUL_REAL_PAIR(macro)`: macro table for operand categories and kinds.
- Real kinds covered locally are 4 and 8.
- Integer and unsigned kinds covered locally are 1, 2, 4, and 8.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` generate exported runtime functions.

## Control Flow
The file expands the real pair table for allocating entry points and then for direct-result entry points. The generated functions delegate immediately into `MatmulHelper` from `matmul.h`.

## Dependencies
The only implementation dependency is `matmul.h`. Extended real kinds are not instantiated here; they are split into `matmul-extypes-real10.cpp` and `matmul-extypes-real16.cpp`.

## Integration Points
This is the standard real MATMUL symbol provider for compiler-generated calls involving REAL(4), REAL(8), and standard integer/unsigned operands.

## Risks
The table must match front-end lowering expectations for mixed numeric result kinds. Extended kinds must remain in their separate files to preserve target-conditional build behavior. Missing unsigned combinations would affect extension support.

## Test/Build Signals
Builds should produce allocating and direct symbols for every table entry. Runtime tests should cover REAL(4), REAL(8), mixed integer/real, unsigned/real, and result descriptor direct mode.
