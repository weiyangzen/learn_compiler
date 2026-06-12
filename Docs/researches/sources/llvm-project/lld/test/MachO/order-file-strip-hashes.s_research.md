# Research: sources/llvm-project/lld/test/MachO/order-file-strip-hashes.s

## Purpose
Ensures lld strips hash/comment text from order-file lines only where intended and still resolves symbol priorities. The file is a lit-style regression test for Order file parsing with comments and stripped hash suffixes.

## Important APIs/Data Structures
`-order_file`, order-file parser comment syntax, symbol names containing hash-like text, and disassembly order checks. Source-local sections include `__DATA,__objc_const`, `__DATA,__objc_data`, `__DATA,__objc_classrefs`. Source-local symbols/directives include `_main`, `A`, `_B`, `C.__uniq.111111111111111111111111111111111111111.llvm.2222222222222222222`.

## Control Flow
The test writes order-file entries with hashes/comments, links assembly with named functions, and checks the final function layout.
The RUN pipeline has 4 command lines; it starts with `rm -rf %t && split-file %s %t` and finishes with `llvm-nm --numeric-sort --format=just-symbols %t/a.out | FileCheck %s`.

## Dependencies
Uses `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%lld`, `FileCheck`, `llvm-nm`; split-file members: `a.s`, `ord-1`.

## Integration Points
Covers SectionPriorities order-file parsing before layout.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Parser changes can strip too much from valid symbol names or treat comments as symbols, causing unexpected layout.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Disassembly/FileCheck confirms functions are ordered according to stripped entries.
Additional signals: sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t && split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/a.s -o %t/a.o`.
