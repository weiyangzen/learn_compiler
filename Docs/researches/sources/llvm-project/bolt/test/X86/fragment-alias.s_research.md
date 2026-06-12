# Research: sources/llvm-project/bolt/test/X86/fragment-alias.s

## Purpose
Reproduces the case where a cold fragment label aliases the exact address of its parent function.

## Important APIs/Data Structures
The source declares `main.cold` and `main` at the same location, both function typed, with a single `ret` body and overlapping sizes.

Source-level symbols observed: no exported symbols in this source fixture.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT is expected to warn that the fragment maps to the same function as the parent rather than crashing or creating a cyclic fragment relationship.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates BOLT's fragment-parent discovery, symbol alias handling, and warning path.

## Risks
Alias fragments can cause duplicate function identities, recursive parent mapping, or incorrect cold-fragment layout decisions.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc --filetype=obj --triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clang %cflags %t.o -o %t`
- `RUN: llvm-bolt %t -o %t.out 2>&1 | FileCheck %s`

Representative check anchors:
- `CHECK: BOLT-WARNING: fragment maps to the same function as parent: main/1(*2)`

