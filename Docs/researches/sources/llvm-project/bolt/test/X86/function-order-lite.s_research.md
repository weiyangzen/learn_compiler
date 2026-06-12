# Research: sources/llvm-project/bolt/test/X86/function-order-lite.s

## Purpose
Checks that user-specified function order takes precedence over lite-mode filtering.

## Important APIs/Data Structures
The fixture defines `main`, profiled `testfunc`, and unprofiled `foo.__uniq.123`; an external order file lists functions to retain/reorder.

Source-level symbols observed: `main`, `testfunc`, `foo.__uniq.123`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT in lite mode reports only one profiled function but still prints both `main` and `foo.__uniq.123` after `reorder-functions`, proving order-file inclusion overrides profile filtering.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates fdata profile selection, lite mode, user function-order parsing, and unique symbol naming.

## Risks
The failure mode is dropping user-ordered unprofiled functions, making explicit layout controls unreliable in lite builds.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: link_fdata %s %t.o %t.fdata`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe --data %t.fdata --lite --reorder-functions=user \`
- `RUN:   --function-order=%p/Inputs/order-lite.txt -o %t -print-all 2>&1 \`
- `RUN:   | FileCheck %s`

Representative check anchors:
- `CHECK: 1 out of 3 functions in the binary (33.3%) have non-empty execution profile`
- `CHECK-DAG: Binary Function "main" after reorder-functions`
- `CHECK-DAG: Binary Function "foo.__uniq.123" after reorder-functions`

