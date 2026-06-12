# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/RestrictSystemLibcHeadersCheck.cpp

## Purpose
Implements an LLVM libc specialization of the portability restricted-includes check that permits compiler-provided headers but restricts other system libc headers.

## Important APIs/Data Structures
Important APIs are `RestrictedIncludesPPCallbacks`, its override of `InclusionDirective`, and `RestrictSystemLibcHeadersCheck::registerPPCallbacks`.

## Control Flow
Registration computes the compiler resource include directory from `HeaderSearchOptions::ResourceDir/include` and installs a callback. For each include, the callback allows system includes whose search path equals that compiler include directory, otherwise delegates to `portability::RestrictedIncludesPPCallbacks`, which applies the inherited `-*` restriction configuration.

## Dependencies
Depends on Clang `Preprocessor`, `HeaderSearch`, `HeaderSearchOptions`, source manager file characteristics, LLVM path helpers, and the portability restricted-includes implementation.

## Integration Points
Registered as `llvmlibc-restrict-system-libc-headers`. It customizes an existing portability check for LLVM libc's freestanding build constraints.

## Risks
The comparison uses exact `SearchPath` equality against the derived compiler include path, so path normalization and resource-dir configuration matter. The constructor's `-*` default means behavior is mostly inherited from the base restricted-includes policy.

## Test/Build Signals
Build signal requires linking `clangTidyPortabilityModule`. Tests should cover compiler-resource headers, non-compiler system libc headers, local headers, angled includes, and resource-dir path variants.
