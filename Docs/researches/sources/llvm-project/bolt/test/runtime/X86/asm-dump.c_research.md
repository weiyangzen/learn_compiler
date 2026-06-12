# Research: sources/llvm-project/bolt/test/runtime/X86/asm-dump.c

## Purpose
This test validates BOLT's `--asm-dump` feature by dumping optimized assembly for `main`, reassembling it, reconstructing fdata, and feeding it back into BOLT.

## Important APIs and Data Structures
Important functions/APIs are `main`, `puts`, `strncmp`, and `strlen`. The important generated artifact is `%t/main.s` containing `.globl main`, CFI, local basic-block labels, and embedded `# FDATA` comments.

## Control Flow
The test compiles and instruments the program, runs it to collect fdata, invokes BOLT with `--asm-dump`, FileChecks the dumped assembly, assembles it with `llvm-mc`, rebuilds fdata with `link_fdata`, relinks, and verifies BOLT can consume the reconstructed profile.

## Dependencies
It depends on BOLT runtime instrumentation, asm dump, clang, llvm-mc, llvm-strip, `link_fdata`, and FileCheck.

## Integration Points
It integrates BOLT's assembly emission with the rest of the profile/reoptimization pipeline.

## Risks
Dumped assembly must be both human-readable and machine-consumable. Local symbol naming and missing data dumping are known constraints, hence the test strips dots from compiler-local labels.

## Test/Build Signals
Signals include a BOLT log saying it dumped `main.s`, FileCheck matches inside the assembly file, and a reoptimization log showing one function has non-empty profile.
