# Research: sources/llvm-project/bolt/test/runtime/X86/hot-end-symbol.s

## Purpose
This test reproduces a bug where BOLT treated `__hot_end` as a function name when using `--hot-text`, causing duplicate label emission.

## Important APIs and Data Structures
Important symbols are `main`, `__hot_start`, `foo`, `__hot_end`, `bar`, and `mystring`. Inline fdata marks only `main` as hot.

## Control Flow
The test assembles and links a binary with hot markers, generates fdata, runs BOLT with hot text, hfsort, and splitting, executes the result, and compares symbol order before and after using `llvm-nm`.

## Dependencies
It depends on x86_64 assembly, `link_fdata`, BOLT hot-text emission, function splitting, llvm-nm, and FileCheck.

## Integration Points
It integrates hot text marker management with symbol classification and function layout.

## Risks
The risk is symbol redefinition or treating marker objects as functions. The test also checks that cold hot-marker variants are not emitted unexpectedly.

## Test/Build Signals
Signals are BOLT logging `setting __hot_end to`, input symbol order including `foo` before `__hot_end`, and output order where `main` is followed by `__hot_end` without `__hot_start.cold`.
