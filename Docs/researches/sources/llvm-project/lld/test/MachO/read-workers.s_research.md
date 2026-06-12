# Research: sources/llvm-project/lld/test/MachO/read-workers.s

## Purpose
Smoke-tests lld Mach-O input reading with a configured number of read workers. The file is a lit-style regression test for Basic read-worker option coverage.

## Important APIs/Data Structures
read worker command-line option, object input parsing, `%lld`, and minimal output validation. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
A minimal object is linked with read workers enabled and checked for successful completion or expected trace.
The RUN pipeline has 6 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` and finishes with `not %lld --read-workers=-1 %t.o -o /dev/null 2>&1 | FileCheck %s -DN=-1`.

## Dependencies
Uses the small source-local assembly plus lld lit substitutions.
Additional source-local dependency signals: constraints: REQUIRES: x86 && thread_support; tools: `llvm-mc`, `%lld`, `FileCheck`.

## Integration Points
Covers driver-to-input-reader plumbing for parallel reads.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Threaded read initialization can regress even when normal single-threaded linking works.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Successful RUN completion is the main signal for this smoke test.
Additional signals: sample expected output: `REQUIRES: x86 && thread_support`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o`; `RUN: %lld --read-workers=0 %t.o -o /dev/null`.
