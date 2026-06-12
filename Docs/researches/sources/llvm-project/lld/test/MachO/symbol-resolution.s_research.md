# Research: sources/llvm-project/lld/test/MachO/symbol-resolution.s

## Purpose
Tests Mach-O symbol resolution order among multiple dylibs, object definitions, undefined symbols, and weak/common-like cases present in the file. The file is a lit-style regression test for Dylib and object symbol precedence.

## Important APIs/Data Structures
dylib install names, `-l` search order, bind table output, object definitions, and `llvm-objdump --bind`. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_foo`, `_bar`, `_baz`, `_main`.

## Control Flow
The test creates two dylibs defining the same symbols, links consumers in different orders, and checks which dylib supplies `_foo` while object definitions take precedence for others.
The RUN pipeline has 13 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --macho --bind %t/obj-first | FileCheck %s --check-prefix=OBJ-FIRST`.

## Dependencies
Requires x86 and uses `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `libresolution.s`, `resolution.s`.

## Integration Points
Covers SymbolTable precedence rules for dylib versus object symbols.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Resolution order changes can silently bind clients to different libraries or override local definitions.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Bind table checks for `libresolution` versus `libresolution2` and absence checks for object-defined symbols validate behavior.
Additional signals: check prefixes: `DYLIB-FIRST`, `DYLIB2-FIRST`, `OBJ-FIRST`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libresolution.s -o %t/libresolut`.
