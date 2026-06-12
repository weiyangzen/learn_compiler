# Research: sources/llvm-project/bolt/test/runtime/AArch64/bti-hugify.c

## Purpose
This runtime test ensures BOLT's Hugify pass preserves Branch Target Identification requirements by adding a BTI instruction at `_start` in BTI-enabled AArch64 binaries.

## Important APIs and Data Structures
The C program is a simple `main` printing `Hello world`. The important binary symbols are `_start` and `__bolt_hugify_start_program`, checked through objdump.

## Control Flow
The test builds non-PIE and PIE binaries with `-mbranch-protection=standard` and `-z force-bti`, runs `llvm-bolt --hugify`, and checks the BOLT log and disassembly.

## Dependencies
It depends on AArch64 BTI code generation, BOLT runtime hugify support, clang, objdump, and FileCheck.

## Integration Points
It integrates BTI security properties with BOLT's hot-page/hugify runtime transformation.

## Risks
If BOLT rewrites startup code without BTI landing pads, the transformed binary can violate BTI enforcement. Disassembly formatting and stub sequence changes can affect checks.

## Test/Build Signals
Signals are `binary is using BTI`, `_start` beginning with `bti`, and the hugify start stub branching through `x16`.
