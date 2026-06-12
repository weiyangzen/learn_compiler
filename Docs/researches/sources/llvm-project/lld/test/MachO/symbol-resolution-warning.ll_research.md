# Research: sources/llvm-project/lld/test/MachO/symbol-resolution-warning.ll

## Purpose
Checks that lld warns when a pending prevailing bitcode symbol is later overridden by a post-processed native archive object. The file is a lit-style regression test for LTO pending prevailing symbol post-processing warning.

## Important APIs/Data Structures
LTO bitcode, module asm, LC linker option post-processing, native archive loading, and warning diagnostics. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test compiles bitcode and native objects, links a dylib where a native archive is loaded after LTO, and checks the warning text.
The RUN pipeline has 7 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `%no-fatal-warnings-lld -dylib -lSystem -L%t %t/libf.a %t/m.o -o %t/test.out 2>&1 | FileCheck %s`.

## Dependencies
Requires x86 and uses `opt`, `llc`, `llvm-ar`, `%no-fatal-warnings-lld`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `opt`, `llvm-ar`, `llc`, `FileCheck`; split-file members: `f.ll`, `q.ll`, `m.ll`.

## Integration Points
Covers LTO/native symbol resolution after linker-option processing.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Missing warnings obscure fragile resolution that differs from expected prevailing definitions.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
The expected warning about `_odr` being overridden is the validation signal.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: opt %t/f.ll -o %t/f.o`.
