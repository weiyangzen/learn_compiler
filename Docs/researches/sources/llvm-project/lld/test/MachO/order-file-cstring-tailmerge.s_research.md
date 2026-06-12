# Research: sources/llvm-project/lld/test/MachO/order-file-cstring-tailmerge.s

## Purpose
Checks that ordered cstring literals still tail-merge correctly and keep expected address ordering. The file is a lit-style regression test for Order file priorities with cstring tail merging.

## Important APIs/Data Structures
`-order_file`, `__TEXT,__cstring`, cstring literal merging/tail merging, and `llvm-objdump` section dumps. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test assembles string literals with overlapping suffixes, supplies an order file, links, and verifies the resulting cstring section layout.
The RUN pipeline has 4 command lines; it starts with `rm -rf %t && split-file %s %t` and finishes with `%lld -dylib -arch arm64 --tail-merge-strings -order_file %t/orderfile.txt %t/a.o -o - | llvm-nm --numeric-sort --format=just-symbols - | Fil`.

## Dependencies
Uses Mach-O assembly, `%lld`, `llvm-objdump`/`llvm-otool` style string dumps, and `FileCheck`; source-local requirements govern platform support.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%lld`, `FileCheck`, `llvm-nm`; split-file members: `a.s`, `orderfile.txt`.

## Integration Points
Touches SectionPriorities and CStringSection tail-merging behavior.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Ordering can inhibit suffix merging or tail merging can ignore requested priorities, causing address-sensitive tests to fail.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck expects a precise cstring dump/order after linking with the order file.
Additional signals: check prefixes: `MERGED`; sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t && split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/a.s -o %t/a.o`.
