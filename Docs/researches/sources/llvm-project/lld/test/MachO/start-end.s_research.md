# Research: sources/llvm-project/lld/test/MachO/start-end.s

## Purpose
Tests lld support for special section-boundary symbols, including renamed sections, undefined/dynamic cases, and entry-point use. The file is a lit-style regression test for Synthetic `section$start$` and `section$end$` symbols.

## Important APIs/Data Structures
`section$start$SEG$SECT`, `section$end$SEG$SECT`, `-rename_section`, `-u`, `-U`, `-e`, symbol tables, function starts, and disassembly. Source-local sections include `__FOO,__bar`, `__WHAT,__ever`, `__TEXT,__aftertext`, `__TEXT,__aftercstring`, `__TEXT,__fill`. Source-local symbols/directives include `section$start$ACTUAL$symbol`, `section$end$ACTUAL$symbol`, `_main`, `_otherfun`, `segment$start$REGULAR`, `segment$end$REGULAR`.

## Control Flow
The test assembles sections and boundary-symbol references, links with renames and undefined/defined special symbols, then checks symbol values, disassembly references, and entry-point selection.
The RUN pipeline has 58 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `FileCheck %s --check-prefix=SEG < %t-seg-dump.txt`.

## Dependencies
Uses `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-otool`; split-file members: `order.txt`, `main.s`, `foo.s`, `seg.s`.

## Integration Points
Covers synthetic symbol creation during section layout and its interaction with driver options.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Boundary symbols depend on final layout; creating them too early or after renames can produce wrong addresses.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Symbol table, section header, function-start, and main-entry checks validate the behavior.
Additional signals: check prefixes: `MAINENTRY`, `OTHERENTRY`, `SEG`, `STRIP`, `STRIP2`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/main.s -o %t/main.o`.
