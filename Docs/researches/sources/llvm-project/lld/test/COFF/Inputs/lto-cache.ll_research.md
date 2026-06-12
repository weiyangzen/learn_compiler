# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-cache.ll

## Purpose
Small LLVM IR module for exercising lld's LTO cache behavior. It defines `main` and calls an external variadic `globalfunc`.

## Important APIs/Data Structures
Uses x86_64 Windows MSVC datalayout/triple, `define i32 @main()`, and `declare void @globalfunc(...)`.

## Control Flow
LTO compiles the IR, preserves the external call, and participates in cache key creation. Repeated links can verify cache hits/misses while symbol resolution still requires `globalfunc` from another input or import.

## Dependencies
Depends on LLVM bitcode reader, LTO code generation, lld's `/lldltocache` or equivalent cache path, and external symbol resolution.

## Integration Points
Used by COFF LTO cache tests to observe cached object production without a large module.

## Risks
Changing the IR body changes the cache key and can invalidate expected cache filenames or counts. Removing the external call may reduce symbol-resolution coverage.

## Test/Build Signals
Test signals include cache files being created/reused and final link success with `main` and `globalfunc` handled as expected.

