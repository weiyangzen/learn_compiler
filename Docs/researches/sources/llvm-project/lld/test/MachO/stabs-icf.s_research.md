# Research: sources/llvm-project/lld/test/MachO/stabs-icf.s

## Purpose
Tests that ICF does not leave STABS debug entries pointing at removed or incorrectly folded functions. The file is a lit-style regression test for STABS debug symbols with identical code folding.

## Important APIs/Data Structures
`--icf=all`, STABS entries, function symbols, `llvm-objdump --syms`, and debug symbol checks. Source-local sections include `__DWARF,__debug_str,regular,debug`, `__DWARF,__debug_abbrev,regular,debug`, `__DWARF,__debug_info,regular,debug`. Source-local symbols/directives include `_bar`, `_bar2`, `_baz`, `_baz2`, `_main`.

## Control Flow
The test assembles foldable functions with debug symbols, links with ICF, and checks the resulting symbol/debug table.
The RUN pipeline has 5 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` and finishes with `dsymutil -s %t_icf_stabs | FileCheck %s -DDIR=%t_icf_stabs -DSRC_PATH=%t.o --check-prefixes=ICF_STABS`.

## Dependencies
Uses `llvm-mc`, `%lld`, dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `FileCheck`.

## Integration Points
Covers interaction between ICF and debug symbol table emission.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Folding code without updating/removing debug entries can produce misleading or invalid debug info.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck confirms symbol table entries and folded function/debug behavior.
Additional signals: check prefixes: `ICF_STABS`; sample expected output: `REQUIRES: x86`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o`; `RUN: %lld -lSystem --icf=all %t.o -o %t`.
