# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-complex.cpp

## Purpose
`matmul-complex.cpp` instantiates ordinary `MATMUL` entry points for standard complex-involving operand combinations.

## Important APIs/Data Structures
- `FOREACH_MATMUL_COMPLEX_PAIR(macro)`: enumerates integer, unsigned, real, and complex combinations involving complex kinds.
- Complex kinds covered locally are 4 and 8.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE`: generate allocating and direct-result exports.

## Control Flow
The file expands the complex pair table twice, once for allocating results and once for direct-result calls. All shape validation, result type calculation, and multiplication logic come from `matmul.h`.

## Dependencies
The file depends on `matmul.h` and its C ABI/runtime macros. Extended complex kinds are handled by the separate extended-type source files.

## Integration Points
Compiler-lowered MATMUL calls involving COMPLEX(4) or COMPLEX(8) link against the generated symbols from this file. Mixed real/integer/unsigned with complex combinations are included so result typing can promote through the shared helper.

## Risks
The macro table is large and manually maintained; omissions become link-time failures. Complex arithmetic relies on the shared `CppTypeFor` complex type and result-type rules. Future BLAS integration in the header must preserve these instantiations.

## Test/Build Signals
Tests should include complex-complex, real-complex, integer-complex, and complex-real cases for both allocating and direct entry points. Build signals are successful generation of every macro-expanded symbol.
