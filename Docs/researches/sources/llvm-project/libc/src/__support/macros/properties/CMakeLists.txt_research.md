# Research: sources/llvm-project/libc/src/__support/macros/properties/CMakeLists.txt

## Purpose
Declares CMake header-library targets for libc platform/compiler/type property detection headers.

## Important APIs/Data Structures
- Registers `architectures`, `compiler`, `os`, `cpu_features`, `types`, and `complex_types` header libraries.
- Encodes dependency relationships among property headers and public libc type/macro headers.

## Control Flow
- The file is declarative; `cpu_features` depends on architecture detection, while `types` depends on architecture/compiler/cpu/os and public float/int type headers.
- `complex_types` depends on `types` plus public complex float typedef headers.

## Dependencies
- CMake dependencies include `libc.hdr.float_macros`, `libc.hdr.stdint_proxy`, float16 macros, float128 types, cfloat16, and cfloat128.

## Integration Points
- Provides build targets consumed by `macros/config.h`, `attributes.h`, and type-aware support code.
- Keeps target property detection modular in the libc build graph.

## Risks
- Dependency drift between included headers and CMake `DEPENDS` can cause fragile builds.
- Public type header target changes can break property target resolution.

## Test/Build Signals
- CMake configure should instantiate every property header library.
- Header self-sufficiency checks should compile each property target with only declared dependencies.
