# Research: sources/llvm-project/bolt/test/runtime/X86/gotoff-large-code-model.s

## Purpose
This test covers BOLT handling of a canonical x86_64 large-code-model GOT-relative sequence using `_GLOBAL_OFFSET_TABLE_-label`.

## Important APIs and Data Structures
Important symbols are `init_impls`, `main`, `.LC2`, `_GLOBAL_OFFSET_TABLE_`, and `puts`; relocation comments document GOTPC64, GOTOFF64, and PLTOFF64 uses.

## Control Flow
`main` calls `init_impls`, which derives the GOT base from label `1b`, computes the string and PLT target, calls `puts`, and returns. BOLT rewrites `init_impls` and the result is executed.

## Dependencies
It depends on x86_64 relocation support, clang linking, BOLT lite rewriting, and libc.

## Integration Points
It integrates BOLT relocation rewriting with large-code-model position calculations.

## Risks
A relocation addend or base-label mistake will print garbage or call the wrong address.

## Test/Build Signals
Signals are successful rewrite and runtime output `Hello, world`.
