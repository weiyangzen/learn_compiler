# Research: sources/llvm-project/lld/test/MachO/symtab.s

## Purpose
Checks symbol types, visibilities, weak/private extern flags, undefined/dynamic references, and dysymtab ranges. The file is a lit-style regression test for Mach-O symbol and dynamic symbol table emission.

## Important APIs/Data Structures
Mach-O nlist symbols, `llvm-readobj --syms --macho-dysymtab`, weak definitions, private externs, dylib imports, and section symbols. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_dynamic`, `_main`, `_external`, `_private_external`, `_external_weak`, `_private_external_weak`, `_unreferenced`.

## Control Flow
The test builds several objects plus a dylib, links an executable, and checks the sorted symbol table and dysymtab metadata in detail.
The RUN pipeline has 8 command lines; it starts with `rm -rf %t && split-file %s %t` and finishes with `obj2yaml %t/test | FileCheck %s --check-prefix=YAML`.

## Dependencies
Requires x86 and uses `split-file`, `llvm-mc`, `%lld`, `llvm-readobj`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-readobj`, `FileCheck`; split-file members: `libfoo.s`, `test.s`, `test2.s`.

## Integration Points
Covers final symbol table serialization and dynamic symbol categorization.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Symbol table regressions affect debuggers, dynamic loader metadata, and downstream tooling.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Large `CHECK` block over sorted symbols and dysymtab is the primary signal.
Additional signals: check prefixes: `YAML`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t && split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o`.
