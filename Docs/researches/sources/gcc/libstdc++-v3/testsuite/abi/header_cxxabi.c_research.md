# Research: sources/gcc/libstdc++-v3/testsuite/abi/header_cxxabi.c

## Purpose
- Compile-only header-compatibility check ensuring `<cxxabi.h>` is acceptable to a C compiler, not just C++ front ends.

## Important APIs/Data Structures
- Includes `<cxxabi.h>` and nothing else.
- dg directives force language mode `-x c` and skip invalid C++ standard options.

## Control Flow
- No executable flow.
- The translation unit passes if the header parses as C in the configured environment.

## Dependencies
- Depends on `<cxxabi.h>` being guarded correctly for C compilation.
- Uses DejaGnu skip logic to avoid incompatible option combinations.

## Integration Points
- Protects external ABI consumers and mixed-language tooling that include the ABI header from C code.

## Risks
- Parsing success does not guarantee every declaration is useful from C, only that the header is syntactically consumable.
- Configuration-sensitive because command-line options can affect whether the test is meaningful.

## Test/Build Signals
- `dg-do compile`, `dg-options "-x c"`, and the C/C++ skip filter make this a pure header-language-mode validation.
