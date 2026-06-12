# Research: sources/llvm-project/bolt/test/X86/fragment-lite-reverse.s

## Purpose
Checks lite-mode behavior when profile data exists only for cold fragments and parent functions are otherwise ignored.

## Important APIs/Data Structures
The file defines hot parents `main`, `foo`, and local `bar`, plus `.text.cold` siblings `main.cold.1`, `foo.cold.1`, and `bar.cold.1` carrying fdata.

Source-level symbols observed: `main`, `foo`, `main.cold.1`.

Relevant sections/directives observed: `.text.cold`.

## Control Flow
BOLT in lite mode must skip processing these fragments together with their ignored parents, emitting the expected info messages.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates lite filtering, fdata symbol naming, local/global fragment matching, and parent-child fragment policy.

## Risks
Processing a fragment without its ignored parent could build incomplete CFGs or emit inconsistent split-function layout.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: link_fdata %s %t.o %t.fdata`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.out --lite=1 --data %t.fdata -v=1 2>&1 \`
- `RUN:   | FileCheck %s`

Representative check anchors:
- `CHECK: BOLT-INFO: skipping processing main.cold.1 together with parent function`
- `CHECK: BOLT-INFO: skipping processing foo.cold.1/1 together with parent function`
- `CHECK: BOLT-INFO: skipping processing bar.cold.1/1 together with parent function`

