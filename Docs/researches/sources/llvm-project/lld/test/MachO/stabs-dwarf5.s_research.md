# Research: sources/llvm-project/lld/test/MachO/stabs-dwarf5.s

## Purpose
Ensures lld preserves or emits expected STABS debug symbols when input debug info uses DWARF v5. The file is a lit-style regression test for STABS entries referencing DWARF v5 debug info.

## Important APIs/Data Structures
STABS symbol table entries, DWARF v5 sections, `llvm-dwarfdump`/`llvm-readobj --syms`, and FileCheck. Source-local sections include `__DWARF,__debug_str_offs,regular,debug`, `__DWARF,__debug_str,regular,debug`, `__DWARF,__debug_abbrev,regular,debug`, `__DWARF,__debug_info,regular,debug`. Source-local symbols/directives include `_main`.

## Control Flow
Assembly with debug/STABS-like records is linked and dumped to check source/file/function debug symbol entries.
The RUN pipeline has 3 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin -dwarf-version=5 %s -o %t.o` and finishes with `dsymutil -s %t | FileCheck %s -DDIR=%t -DSRC_PATH=%t.o`.

## Dependencies
Uses `llvm-mc`, `%lld`, LLVM debug/symbol dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `FileCheck`.

## Integration Points
Covers debug symbol preservation in the Mach-O symbol table writer.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Debug entries are easy to strip or mis-order when changing symbol-table sorting.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck on STABS/debug symbol output is the validation signal.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin -dwarf-version=5 %s -o %t.o`; `RUN: %lld -lSystem %t.o -o %t`.
