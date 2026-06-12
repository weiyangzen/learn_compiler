# Research: sources/llvm-project/bolt/test/X86/fragmented-symbols.s

## Purpose
Checks that split-function symbols are allocated to correct cold sections and that empty split fragments are not emitted.

## Important APIs/Data Structures
The fixture defines exception-aware `_Z3foov` with landing pads, helper functions, LSDA metadata, and split candidates around calls and landing-pad blocks.

Source-level symbols observed: `_Z3barv`, `_Z3bazv`, `_Z3foov`, `__gxx_personality_v0`, `main`.

Relevant sections/directives observed: `.gcc_except_table`.

## Control Flow
BOLT runs `--split-functions --split-strategy=all`, prints split points, and then `llvm-nm`/`llvm-objdump --syms` verify `.cold.1`, `.cold.2`, and `.cold.3` section placement while `.cold.0` is absent.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: x86_64-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates function splitting, exception landing-pad handling, cold-section naming, and symbol table emission.

## Risks
Empty fragment symbols can pollute symbol tables or point at incorrect sections, while misplaced exception fragments can break unwinding.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clangxx %cxxflags %t.o -o %t.exe -Wl,-q -no-pie`
- `RUN: llvm-bolt %t.exe -o %t.bolt --split-functions --split-strategy=all \`
- `RUN:         --print-split --print-only=_Z3foov 2>&1 | \`
- `RUN:     FileCheck %s --check-prefix=CHECK-SPLIT`
- `RUN: llvm-nm %t.bolt | FileCheck %s --check-prefix=CHECK-COLD0`
- `RUN: llvm-objdump --syms %t.bolt | \`
- `RUN:     FileCheck %s --check-prefix=CHECK-SYMS`

Representative check anchors:
- `CHECK-SPLIT: .LLP0 (4 instructions, align : 1)`
- `CHECK-SPLIT: -------   HOT-COLD SPLIT POINT   -------`
- `CHECK-SPLIT-EMPTY: `
- `CHECK-SPLIT-NEXT: -------   HOT-COLD SPLIT POINT   -------`
- `CHECK-SPLIT-EMPTY: `
- `CHECK-SPLIT-NEXT: .LFT0 (2 instructions, align : 1)`
- `CHECK-COLD0-NOT: _Z3foov.cold.0`
- `CHECK-SYMS: .text.cold.1`

