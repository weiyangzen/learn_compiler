# Research: sources/gcc/libgo/runtime/go-memmove.c

## Purpose
This file implements `runtime.memmove` in a way that preserves pointer-sized move atomicity better than a plain libc `memmove` might.

## Important APIs/Data Structures
The main API is `gomemmove(void *dst, void *src, uintptr len)`, exported as `runtime.memmove`. It uses pointer-sized chunk movement after checking alignment and overlap.

## Control Flow
The function fast-exits on zero length, falls back to builtin `memmove` for unaligned or too-small ranges, copies any byte tail first, computes the number of full pointer-sized words remaining, then chooses forward or backward copying depending on overlap so that all full words move safely without clobbering unread data.

## Dependencies
It depends on runtime integer types and compiler builtins only.

## Integration Points
This is a core runtime primitive used by compiler-generated and runtime code that moves memory possibly containing pointers. The comment makes clear it exists because libc implementations are not required to preserve pointer-sized atomicity.

## Risks
Subtle overlap and alignment bugs would corrupt heap objects in hard-to-debug ways. The assumption that aligned, pointer-containing values always arrive pointer aligned is also an invariant that callers must uphold.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
