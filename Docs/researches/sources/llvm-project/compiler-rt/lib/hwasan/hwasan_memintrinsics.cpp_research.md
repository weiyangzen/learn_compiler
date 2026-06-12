# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_memintrinsics.cpp

## Purpose
This file implements HWASan-checked versions of `memset`, `memcpy`, and `memmove` for compiler-emitted or runtime ABI calls.

## Important APIs/Data Structures
The exported functions are `__hwasan_memset`, `__hwasan_memcpy`, `__hwasan_memmove`, and match-all variants taking an extra tag byte. They use `CheckAddressSized` with recoverable load/store access types.

## Control Flow
Each function checks destination ranges for writes and source ranges for reads before calling the real C library intrinsic. Match-all variants skip checking a range when its pointer tag equals the supplied match-all tag.

## Dependencies
The file depends on `<string.h>`, core HWASan helpers, checks, flags, the internal interface header, and sanitizer libc declarations.

## Integration Points
Compiler instrumentation can lower memory intrinsics to these runtime calls. Interceptor code may also rely on the same checked behavior for intrinsic-like operations.

## Risks
The checks use recoverable mode, so behavior depends on `halt_on_error` and recoverability. Calling libc `memcpy`/`memmove` after checks assumes the libc calls themselves are safe with tagged pointers on the platform.

## Test/Build Signals
HWASan tests for instrumented `memcpy`, `memmove`, and `memset` validate this file. Match-all behavior should be covered by tests that intentionally bypass checking for a specific tag.
