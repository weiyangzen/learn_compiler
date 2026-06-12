# Research: sources/llvm-project/libc/config/gpu/spirv/headers.txt

## Purpose
Declares the public header targets for the SPIR-V GPU LLVM libc configuration.

## Important APIs/data structures
`TARGET_PUBLIC_HEADERS` includes only `ctype`, `string`, and `strings` header targets.

## Control flow
The file is a single CMake list assignment with no branches.

## Dependencies
Each listed include target must exist in LLVM libc's header generation system. The set depends on matching SPIR-V-compatible entrypoints for declared functions.

## Integration points
This header inventory defines the user-facing SPIR-V libc include surface and pairs with `entrypoints.txt`.

## Risks
The minimal header set avoids overexposure but can break consumers that assume common C headers such as `errno.h` are public even though `errno` is an active entrypoint.

## Test/build signals
Build-time header target resolution and SPIR-V compile tests including these headers are the main signals.
