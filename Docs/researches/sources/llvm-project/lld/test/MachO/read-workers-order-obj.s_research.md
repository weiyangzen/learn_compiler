# Research: sources/llvm-project/lld/test/MachO/read-workers-order-obj.s

## Purpose
Tests that parallel object-file reading preserves deterministic symbol/object processing order where observable. The file is a lit-style regression test for Deterministic object reading with read workers.

## Important APIs/Data Structures
read worker count option, object input ordering, symbols/functions in small assembly members, and trace/check output. Source-local sections include `__TEXT,obj_foo`, `__TEXT,dylib_foo`. Source-local symbols/directives include `_foo`, `_main`.

## Control Flow
The test assembles ordered object inputs, links with worker settings, and checks that emitted layout or trace output remains stable.
The RUN pipeline has 8 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --syms --macho %t/test.out | FileCheck %s --check-prefix SECTION`.

## Dependencies
Uses `split-file`, `llvm-mc`, `%lld`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%no-lsystem-lld`, `%lld`, `FileCheck`, `llvm-nm`, `llvm-objdump`; split-file members: `obj-rival.s`, `dylib.s`, `test.s`.

## Integration Points
Covers the Mach-O parallel input reader for raw object files.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Parallel reads can introduce nondeterministic ordering in symbols, diagnostics, or layout if results are consumed prematurely.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck on output order validates determinism.
Additional signals: sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-macos11.0 %t/obj-rival.s -o %t/obj-rival.o`.
