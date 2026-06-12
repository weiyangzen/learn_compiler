# Research: sources/llvm-project/lld/test/COFF/Inputs/libcall-archive.ll

## Purpose
LLVM IR fixture that defines a 32-bit Windows `memcpy` function. It supports tests where LTO-generated library calls are satisfied from an archive member.

## Important APIs/Data Structures
Uses i686 Windows datalayout/triple and defines `void @memcpy()` returning immediately.

## Control Flow
During LTO or link-time symbol resolution, an undefined `memcpy` can cause archive extraction of this IR/object member. The function body is trivial so the test isolates archive extraction behavior.

## Dependencies
Depends on LLVM bitcode/IR parsing, Windows i686 target lowering, archive lazy symbol resolution, and lld LTO integration.

## Integration Points
Paired with `libcall-archive.s` or a parent test that emits a libcall requiring `memcpy` from an archive.

## Risks
Renaming `memcpy` or changing target triple can alter built-in/libcall recognition. A nontrivial body would add optimizer noise to an archive-resolution test.

## Test/Build Signals
Successful tests show the `memcpy` member extracted and no unresolved libcall after LTO/link.

