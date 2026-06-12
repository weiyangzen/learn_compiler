# Research: sources/llvm-project/lld/test/MachO/section-order.s

## Purpose
Validates lld Mach-O output section ordering across segments and custom sections. The file is a lit-style regression test for Default section ordering.

## Important APIs/Data Structures
section headers, segment/section names, `.section`, and dump checks. Source-local sections include `__TEXT,foo`, `__TEXT,bar`, `__TEXT,foo,regular,pure_instructions`. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
Assembly defines sections in a controlled order; lld links and the test checks the canonical output order rather than raw input order.
The RUN pipeline has 16 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --macho --section-headers %t/synth-section-order | FileCheck %s --check-prefix=CHECK-SYNTHETIC-ORDER`.

## Dependencies
Uses `llvm-mc`, `%lld`, dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `1.s`, `2.s`.

## Integration Points
Covers Layout.cpp/OutputSegment ordering policy.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Section order affects ABI conventions, start/end symbols, and downstream tests that assume canonical layout.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Ordered section-header FileCheck lines validate layout.
Additional signals: check prefixes: `CHECK-12`, `CHECK-21`, `CHECK-SYNTHETIC-ORDER`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/1.s -o %t/1.o`.
