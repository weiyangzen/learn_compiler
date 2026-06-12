# Research: sources/llvm-project/lld/test/MachO/rename.s

## Purpose
Tests Mach-O rename options for symbols, install names, sections, and their impact on metadata and references. The file is a lit-style regression test for Install-name and symbol/section renaming options.

## Important APIs/Data Structures
`-rename_section`, rename-related linker options in RUN lines, symbol table dumps, section headers, and disassembly. Source-local sections include `__FROM_SECT,__from_sect`, `__FROM_SEG,__from_seg`. Source-local symbols/directives include `_from_sect`, `_from_seg`, `_main`.

## Control Flow
The test assembles objects, links with rename options, and checks that sections/symbols/load commands have expected new names while references still resolve.
The RUN pipeline has 44 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-otool -l %t.dylib | FileCheck --check-prefix=SECTSEGNO %s`.

## Dependencies
Uses `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `FileCheck`, `llvm-otool`; split-file members: `main.s`, `small.s`.

## Integration Points
Covers driver option parsing, output-section naming, and symbol alias/rename handling.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Renaming after layout can desynchronize section-start symbols, relocations, and load command names.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck over section headers, symbols, and disassembly is the validation signal.
Additional signals: check prefixes: `BAD1`, `BAD2`, `SECTSEGNO`, `SECTSEGSOME`, `SECTSEGYES`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/main.s -o %t.o`.
