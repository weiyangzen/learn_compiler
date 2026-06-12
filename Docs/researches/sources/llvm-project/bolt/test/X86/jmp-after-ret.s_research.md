# Research: sources/llvm-project/bolt/test/X86/jmp-after-ret.s

## Purpose
Checks unreachable-code elimination for an unconditional branch that appears after a return.

## Important APIs/Data Structures
The `main` body returns before a trailing jump/label region, producing an unreachable basic block in assembly.

Source-level symbols observed: `main`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT should report `UCE removed 1 blocks`, proving it identifies and removes the dead branch block.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates basic-block discovery, terminator semantics, and UCE diagnostics.

## Risks
If the post-ret jump is treated as reachable fallthrough, BOLT may preserve dead code and distort CFG/layout decisions.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown \`
- `RUN:   %s -o %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt | FileCheck %s`

Representative check anchors:
- `CHECK: UCE removed 1 blocks`

