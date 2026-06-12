# Research: sources/llvm-project/bolt/test/X86/hlt-terminator.s

## Purpose
Checks that X86 `hlt` is treated as a terminator only under the default user-level semantics, while ring-0 mode can allow fallthrough.

## Important APIs/Data Structures
The function `main` contains `hlt` followed by `retq`, with no other control flow.

Source-level symbols observed: `main`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT with `--terminal-x86-hlt=0` prints one basic block and preserves `hlt; retq`; the default run prints two basic blocks, treating `hlt` as terminal.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates X86 instruction semantics flags, CFG construction, and binary emission.

## Risks
Using the wrong semantic mode can either hide reachable ring-0 code after `hlt` or incorrectly allow user-mode fallthrough.

## Test/Build Signals
Primary RUN directives:
- `RUN: %clang %cflags %s -static -o %t.exe -nostdlib`
- `RUN: llvm-bolt %t.exe --print-cfg --print-only=main --terminal-x86-hlt=0 \`
- `RUN:   -o %t.ring0 2>&1 | FileCheck %s --check-prefix=CHECK-RING0`
- `RUN: llvm-bolt %t.exe --print-cfg --print-only=main \`
- `RUN:   -o %t.ring3 2>&1 | FileCheck %s --check-prefix=CHECK-RING3`
- `RUN: llvm-objdump -d %t.ring0 --print-imm-hex | FileCheck %s --check-prefix=CHECK-BIN`

Representative check anchors:
- `CHECK-RING0: BB Count    : 1`
- `CHECK-RING3: BB Count    : 2`
- `CHECK-BIN: <main>:`
- `CHECK-BIN-NEXT: f4                            hlt`
- `CHECK-BIN-NEXT: c3                            retq`

