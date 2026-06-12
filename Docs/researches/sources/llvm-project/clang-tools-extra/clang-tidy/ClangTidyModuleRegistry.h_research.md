# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyModuleRegistry.h

## Purpose
`ClangTidyModuleRegistry.h` is a deprecated compatibility include for code that used to include the registry header directly.

## Important APIs/Data Structures
It emits a preprocessor warning that the header will be removed in LLVM 24, includes `ClangTidyModule.h`, and otherwise defines no new APIs.

## Control Flow
The control flow is compile-time only: including this header triggers the `#warning` and then exposes the symbols from `ClangTidyModule.h`.

## Dependencies
It depends solely on `ClangTidyModule.h` and compiler support for `#warning`.

## Integration Points
The integration point is source compatibility for downstream code still including the old header while the actual symbols now live in `ClangTidyModule.h`.

## Risks
The warning can break builds that treat warnings as errors, and the TODO states removal in LLVM 24, so downstream users must migrate includes.

## Test/Build Signals
Build signals include the expected deprecation warning and successful compilation of users after including the replacement header transitively.

