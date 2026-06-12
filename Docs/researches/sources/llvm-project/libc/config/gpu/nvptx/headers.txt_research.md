# Research: sources/llvm-project/libc/config/gpu/nvptx/headers.txt

## Purpose
Declares the public headers exported by the NVPTX GPU LLVM libc configuration.

## Important APIs/data structures
The only data structure is `TARGET_PUBLIC_HEADERS`, containing header targets for assert, ctype, complex, string, strings, signal, float, stdint, inttypes, limits, math, fenv, time, errno, stdlib, stdio, wchar, uchar, features, and locale.

## Control flow
CMake assigns the complete header list with one `set(...)` call. There are no conditional branches in this file.

## Dependencies
Each `libc.include.*` item must correspond to a generated or source-backed LLVM libc public header target. The set should be compatible with the NVPTX entrypoint inventory.

## Integration points
The header list controls what users of the NVPTX libc build can include. It integrates with entrypoint selection, generated header rules, and full-build packaging.

## Risks
Headers can expose declarations for functionality that is incomplete or constrained on GPU. Mismatches with `entrypoints.txt` can produce link-time surprises for APIs that compile but are unavailable.

## Test/build signals
CMake configure and generated-header build failures catch missing header targets. Compile tests that include these headers on NVPTX are the useful coverage signal.
