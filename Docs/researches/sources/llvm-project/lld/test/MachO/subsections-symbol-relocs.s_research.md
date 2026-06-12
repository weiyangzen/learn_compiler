# Research: sources/llvm-project/lld/test/MachO/subsections-symbol-relocs.s

## Purpose
Ensures order files can reorder symbol subsections while relocations to other subsections remain correct. The file is a lit-style regression test for Subsections-via-symbols with relocations and order files.

## Important APIs/Data Structures
`.subsections_via_symbols`, `-order_file`, function relocations/calls, and disassembly checks. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`, `_foo`, `_bar`, `_qux`.

## Control Flow
The test assembles multiple functions in one section, links with two order files, and verifies call targets and final function order.
The RUN pipeline has 6 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t/test-2 | FileCheck %s`.

## Dependencies
Requires x86 and uses `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `order-file-1`, `order-file-2`, `test.s`.

## Integration Points
Covers subsection splitting, section-priority layout, and relocation retargeting.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Moving subsections without adjusting relocations can produce calls to wrong functions.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Disassembly FileCheck confirms call targets and ordered function bodies.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o`.
