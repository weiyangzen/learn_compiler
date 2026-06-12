# Research: sources/llvm-project/lld/test/MachO/order-file.s

## Purpose
Tests lld order-file support for functions, aliases, missing entries, architecture-qualified entries, and diagnostics. The file is a lit-style regression test for General Mach-O order file layout.

## Important APIs/Data Structures
`-order_file`, `-e`, function symbols, subsections-via-symbols, `llvm-objdump -d`, and warning checks. Source-local sections include `__DWARF,__debug_aranges,regular,debug`. Source-local symbols/directives include `"-[Foo`, `doFoo:andBar:]"`, `_main`.

## Control Flow
The test builds several objects/order files, links with order-file options, and verifies symbol/function order plus expected warnings for unresolved order entries.
The RUN pipeline has 70 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `%lld -lSystem -dylib -o %t/test-abs %t/abs.o -order_file %t/ord-abs`.

## Dependencies
Requires the local assembler/linker/dump toolchain and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `llvm-ar`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `ord-1`, `ord-2`, `ord-file-match`, `ord-archive-match`, `ord-file-nomatch`, `ord-arch-match`, `ord-arch-nomatch`, `ord-arch-file-match`, plus 9 more.

## Integration Points
Core coverage for Mach-O SectionPriorities and layout sorting.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Incorrect order matching changes code layout, weakens profile-guided layout assumptions, or emits noisy/missing diagnostics.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck disassembly and warning prefixes validate both layout and parser behavior.
Additional signals: check prefixes: `FOO-FIRST`, `FOO-SECOND`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o`.
