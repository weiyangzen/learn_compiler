# Research: sources/llvm-project/lld/test/MachO/reloc-subtractor.s

## Purpose
Checks paired subtractor/unsigned relocations for symbol differences and their final encoded values. The file is a lit-style regression test for Mach-O SUBTRACTOR relocation handling.

## Important APIs/Data Structures
Mach-O `SUBTRACTOR` relocations, paired relocations, symbol difference expressions, and `llvm-objdump -r`/section dumps. Source-local sections include `__DATA,foo`, `__DATA,bar`. Source-local symbols/directives include `_main`, `_subtrahend_1`, `_subtrahend_2`, `_minuend1`, `_minuend2`.

## Control Flow
Assembly emits expressions that require subtractor relocations; lld links and dump checks verify resolved values and remaining relocations as appropriate.
The RUN pipeline has 7 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --syms --full-contents --rebase %t/arm64 | FileCheck %s`.

## Dependencies
Uses `llvm-mc`, `%lld`, LLVM dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86, aarch64; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `test.s`, `order-file`.

## Integration Points
Covers relocation parsing/application for a Mach-O relocation form with pairing requirements.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Mismatched relocation pairing or wrong symbol base can corrupt address arithmetic.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck validates relocation records or disassembled/immediate values after link.
Additional signals: sample expected output: `REQUIRES: x86, aarch64`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/x86_64.o`.
