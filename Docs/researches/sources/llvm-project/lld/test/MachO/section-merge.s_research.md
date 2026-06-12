# Research: sources/llvm-project/lld/test/MachO/section-merge.s

## Purpose
Tests when input sections with compatible names/attributes are merged into a single output section and when distinct sections remain separate. The file is a lit-style regression test for Merging compatible Mach-O input sections.

## Important APIs/Data Structures
`.section` directives, Mach-O section attributes, output section grouping, and section-header/content dumps. Source-local sections include `__TEXT,__text`. Source-local symbols/directives include `_foo`, `_bar`, `_baz`, `_qux`, `_main`.

## Control Flow
The test assembles objects with similarly named sections and checks output section layout after linking.
The RUN pipeline has 8 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --syms --section=__data --full-contents %t/output | FileCheck %s`.

## Dependencies
Uses LLVM assembler/linker/dump tools and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `foo.s`, `bar.s`, `baz.s`, `qux.s`, `main.s`.

## Integration Points
Covers the section classifier and output section map.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Over-merging loses required attributes; under-merging changes layout and increases section counts.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck on section headers/contents confirms expected merge behavior.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin -o %t/foo.o`.
