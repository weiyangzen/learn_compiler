# Research: sources/llvm-project/bolt/test/X86/interprocedural-ref-entry-point.s

## Purpose
Guards against assertions when interprocedural references target an entry point in a cold section.

## Important APIs/Data Structures
The assembly defines `main`, a separate executable section `a` containing `main.cold.0`, and `.gcc_except_table` labels that reference code regions.

Source-level symbols observed: `main`.

Relevant sections/directives observed: `a`, `.gcc_except_table`.

## Control Flow
BOLT runs `--dump-dot-all --funcs=main.*`; FileCheck asserts the `isValid()` assertion text does not appear.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates function entry-point validation, cold-section function discovery, exception-table references, and DOT dumping.

## Risks
Bad interprocedural reference classification can create invalid BinaryFunction references and crash diagnostic graph generation.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clangxx %cxxflags -no-pie %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.out --dump-dot-all --funcs=main.* \`
- `RUN:   2>&1 | FileCheck %s`

Representative check anchors:
- `CHECK-NOT: Assertion `isValid()' failed.`

