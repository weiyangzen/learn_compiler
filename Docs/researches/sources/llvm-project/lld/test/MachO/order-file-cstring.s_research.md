# Research: sources/llvm-project/lld/test/MachO/order-file-cstring.s

## Purpose
Validates ordering, deduplication, and symbol/address behavior for cstring literals named in order files. The file is a lit-style regression test for Order file handling for cstring literals.

## Important APIs/Data Structures
`-order_file`, `__TEXT,__cstring`, literal labels/subsections, `llvm-objdump`, `llvm-nm`, and FileCheck address comparisons. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`, `_globl_foo1`, `_globl_foo3`.

## Control Flow
Multiple split-file inputs and order-file variants are assembled and linked; dumps check that specified cstrings move before unspecified ones while deduplication and references remain valid.
The RUN pipeline has 22 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-readobj --string-dump=__cstring %t/test-4 | FileCheck %s --check-prefix=FOUR_SEC_ESCAPE`.

## Dependencies
Depends on `split-file`, `llvm-mc`, `%lld`, LLVM dump tools, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%lld`, `FileCheck`, `llvm-nm`, `llvm-objdump`, `llvm-readobj`; split-file members: `ord-1`, `ord-2`, `ord-3`, `ord-4`, `test.s`, `more-cstrings.s`.

## Integration Points
Exercises lld section-priority assignment for literals rather than only functions or data symbols.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
CString dedup and order files interact through offsets, so a bad priority assignment can produce correct strings at wrong referenced addresses.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Check prefixes inspect string section contents, symbol addresses, and relocations for the ordered cstring cases.
Additional signals: check prefixes: `FOUR_SEC`, `FOUR_SEC_ESCAPE`, `FOUR_SYM`, `ONE_SEC`, `ONE_SYM`, `ORIGIN_SEC`, `ORIGIN_SYM`, `THREE_SEC`, `THREE_SYM`, `TWO_SEC`, plus 1 more; sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-darwin  %t/test.s -o %t/test.o`.
