# Research: sources/llvm-project/bolt/test/runtime/AArch64/inline-memcpy.s

## Purpose
This large AArch64 assembly test verifies BOLT's `--inline-memcpy` pass for constant-size memcpy calls and cases that must not be inlined.

## Important APIs and Data Structures
Important functions include size-specific direct tests from 0 through 37 bytes, negative and too-large size cases, unknown-size/register cases, `_memcpy8` handling, and complex operations that require safe temporary register selection.

## Control Flow
The test assembles and links the file, runs `llvm-bolt --inline-memcpy`, checks the reported number of inlined calls, then disassembles the output to confirm precise load/store sequences or preserved calls.

## Dependencies
It depends on AArch64 instruction selection, BOLT memcpy recognition, temporary register liveness, objdump formatting, and FileCheck.

## Integration Points
It integrates a peephole/code-generation optimization with BOLT runtime correctness for rewritten AArch64 binaries.

## Risks
The risk is replacing memcpy with an incorrect sequence for size, alignment, return value, or live registers. Another risk is over-inlining unknown or invalid sizes.

## Test/Build Signals
Signals include `BOLT-INFO: inlined 11 memcpy() calls` and per-function disassembly showing expected `ldrb/strb`, `ldrh/strh`, scalar, SIMD, or preserved `bl memcpy` patterns.
