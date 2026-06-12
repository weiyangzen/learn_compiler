# Research: sources/llvm-project/lld/test/MachO/stabs.s

## Purpose
Provides broad coverage for STABS entries, file/function symbols, OSO paths, and symbol-table ordering in Mach-O links. The file is a lit-style regression test for Mach-O STABS debug symbol emission.

## Important APIs/Data Structures
STABS nlist records, `.stabs`/debug directives, `llvm-readobj --syms`, `llvm-objdump`, and FileCheck. Source-local sections include `__DATA, __data`, `__DATA, more_data`, `__DWARF,__debug_str,regular,debug`, `__DWARF,__debug_abbrev,regular,debug`, `__DWARF,__debug_info,regular,debug`, `OTHER,more_text,regular,pure_instructions`, `__DWARF,__debug_aranges,regular,debug`. Source-local symbols/directives include `_abs`, `_global_var`, `_zero`, `_main`, `_bar`, `_bar2`, `_baz`, `_baz2`, `_qux`, `_quux`; plus 3 more source-local entries.

## Control Flow
The large test builds debug-bearing inputs, links variants, and checks the emitted symbol table and debug entries in detail.
The RUN pipeline has 82 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `FileCheck %s --check-prefix=ABS-PATH --input-file %t.out`.

## Dependencies
Requires the file-local LLVM assembler/link/dump commands and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; UNSUPPORTED: system-windows; tools: `llvm-mc`, `llvm-ar`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-nm`; split-file members: `test.s`, `foo.s`, `no-debug.s`, `abs-path.s`.

## Integration Points
Covers Writer symbol-table generation for debug information and interactions with stripping/layout.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Symbol sorting or stripping changes can easily break debugger-visible metadata while executable code still works.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Multiple FileCheck prefixes over symbol/debug dumps validate the STABS matrix.
Additional signals: check prefixes: `ABS-PATH`, `PIE`, `REL-DOT`, `REL-DOT-EXPLICIT`, `REL-PATH`, `REL-PATH-NO-SLASH`; sample expected output: `REQUIRES: x86`; `UNSUPPORTED: system-windows`; `RUN: rm -rf %t; split-file %s %t`.
