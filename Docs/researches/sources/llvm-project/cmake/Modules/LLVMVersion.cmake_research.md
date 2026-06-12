# Research: sources/llvm-project/cmake/Modules/LLVMVersion.cmake

## Purpose
This module provides default LLVM version variables when they have not already been defined by the including build.

## Important APIs/data structures
- Variables: `LLVM_VERSION_MAJOR`, `LLVM_VERSION_MINOR`, `LLVM_VERSION_PATCH`, and `LLVM_VERSION_SUFFIX`.
- Defaults in this file are major `23`, minor `0`, patch `0`, suffix `git`.

## Control flow
- Each version component is checked independently with `if(NOT DEFINED ...)`.
- Only missing variables are assigned; existing caller-provided values are preserved.

## Dependencies
- Depends only on CMake variable definitions.
- Assumes including projects use these variables to form package versions, resource directories, and generated metadata.

## Integration points
- Shared across LLVM projects and subprojects that need consistent version defaults.
- Downstream modules may combine these variables into `PACKAGE_VERSION` or install paths.

## Risks
- Hard-coded defaults must be updated for each development cycle.
- Independently overriding only some components can create mixed version strings if callers are careless.
- The suffix default `git` is appropriate for development builds but not releases.

## Test/build signals
- Configure signal: version variables are always defined after including the module.
- Packaging/build signal: generated version metadata reflects either caller overrides or these defaults.
