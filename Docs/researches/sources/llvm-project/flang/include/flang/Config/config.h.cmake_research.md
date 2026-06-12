# Research: sources/llvm-project/flang/include/flang/Config/config.h.cmake

## Purpose
This file is the CMake template for Flang's generated internal config header containing version and default linker settings.

## Important APIs/Data Structures
Important generated macros include:
- `FLANG_CONFIG_H`
- `FLANG_VERSION`
- `FLANG_DEFAULT_LINKER`

## Control Flow
CMake substitutes placeholders into this template to produce a guarded internal `config.h`; inclusion defines the version and default linker once.

## Dependencies
It depends on CMake variables embedded in the template, especially `FLANG_VERSION` and `FLANG_DEFAULT_LINKER`.

## Integration Points
The generated header is consumed by internal Flang source, not public headers, and mirrors CMake configuration state into C/C++ compilation.

## Risks
Including generated config from public headers or including it more than once violates the guard contract; missing substitutions would leak literal placeholder text into the build.

## Test/Build Signals
Build signals are generated header presence under the build include tree and compile-time availability of the expected macros.
