# Research: sources/llvm-project/lld/test/MachO/symbol-resolution-error.ll

## Purpose
Checks that lld diagnoses a pending prevailing bitcode symbol overridden by a non-native object from bitcode in a way that would create invalid relocations. The file is a lit-style regression test for ThinLTO pending prevailing symbol conflict error.

## Important APIs/Data Structures
ThinLTO bitcode, archive loading, module asm symbol visibility gap, pending prevailing symbols, and lld error diagnostics. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test builds several ThinLTO archive members, links them with a native/bitcode mix that exposes a late `q_asm` reference, and expects a specific error.
The RUN pipeline has 9 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `not %no-fatal-warnings-lld -lSystem %t/libf.a %t/libq.a %t/libb.a %t/m.o -o %t/test.out 2>&1 | FileCheck %s`.

## Dependencies
Requires x86 and uses `opt --thinlto-bc`, `llvm-ar`, `%no-fatal-warnings-lld`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `opt`, `llvm-ar`, `FileCheck`; split-file members: `f.ll`, `q.ll`, `b.ll`, `m.ll`.

## Integration Points
Covers Mach-O LTO symbol resolution and archive extraction conflict reporting.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Without the error, lld may produce invalid relocations or silently choose the wrong ODR definition.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
The expected `pending prevailing symbol(_q_odr)` error is the signal.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: opt --thinlto-bc %t/f.ll -o %t/f.o`.
