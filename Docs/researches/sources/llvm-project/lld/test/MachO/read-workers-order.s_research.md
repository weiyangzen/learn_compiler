# Research: sources/llvm-project/lld/test/MachO/read-workers-order.s

## Purpose
Validates that read-worker parallelism does not perturb archive or command-line load order. The file is a lit-style regression test for Deterministic archive/member reading with read workers.

## Important APIs/Data Structures
read worker count option, archives/object order, trace or map output, and FileCheck order assertions. Source-local sections include `__TEXT,archive_foo`, `__TEXT,dylib_foo`. Source-local symbols/directives include `_foo`, `_main`.

## Control Flow
The test builds multiple inputs, enables worker reads, links, and checks observable order in the resulting output or trace.
The RUN pipeline has 9 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --syms --macho %t/test.out | FileCheck %s --check-prefix SECTION`.

## Dependencies
Uses LLVM assembly/archive tools plus `%lld` and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `llvm-ar`, `%no-lsystem-lld`, `%lld`, `FileCheck`, `llvm-nm`, `llvm-objdump`; split-file members: `archive.s`, `dylib.s`, `test.s`.

## Integration Points
Targets lld/MachO concurrent file parsing and queue ordering.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Race-dependent archive extraction order can alter symbol resolution and produce flaky tests.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Expected ordered FileCheck lines are the build signal.
Additional signals: sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-macos11.0 %t/archive.s -o %t/archive.o`.
