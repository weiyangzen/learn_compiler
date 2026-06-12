# Research: sources/llvm-project/lld/test/MachO/special-symbol-ld-hidden.s

## Purpose
Tests ld64-compatible special symbols that hide exports based on platform/version rules. The file is a lit-style regression test for Special `ld$hide$` symbol directives.

## Important APIs/Data Structures
`ld$hide$...` special symbol names, export trie/symbol table output, platform version selection, and dump checks. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test assembles ordinary symbols plus special directive symbols, links for target platform/version variants, and checks which symbols remain exported.
The RUN pipeline has 10 command lines; it starts with `rm -rf %t; split-file --no-leading-lines %s %t` and finishes with `llvm-objdump --macho --bind %t/reexport.dylib | FileCheck %s --check-prefix=REEXP`.

## Dependencies
Uses `llvm-mc`, `%lld`, `llvm-nm`/`llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `FileCheck`, `llvm-objdump`; split-file members: `ref-all.s`, `ref-reexported.s`, `libHideFoo.tbd`, `libHasFoo.tbd`, `libReexportSystem2.tbd`.

## Integration Points
Covers special-symbol parsing during symbol table/export trie construction.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Misparsing special names can leak hidden symbols or hide valid APIs on wrong platforms.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck on exported symbols validates version-gated hiding.
Additional signals: check prefixes: `ERROR`, `FOO`, `HAS-FOO`, `REEXP`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file --no-leading-lines %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/ref-all.s -o %t/ref-all.o`.
