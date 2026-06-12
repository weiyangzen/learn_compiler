# Research: sources/llvm-project/lld/test/MachO/read-workers-no-thread-support.s

## Purpose
Checks that the driver handles `--threads`/read-worker configuration correctly when thread support is unavailable. The file is a lit-style regression test for Read-worker option without thread support.

## Important APIs/Data Structures
read worker count option, thread-support feature gating, and lld diagnostics. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
A minimal object is linked under the no-thread-support configuration and the expected diagnostic or successful fallback is checked.
The RUN pipeline has 2 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` and finishes with `not %lld --read-workers=1 %t.o -o /dev/null`.

## Dependencies
The file is tiny and relies on the lit substitutions for an lld build without thread support plus FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86 && !thread_support; tools: `llvm-mc`, `%lld`.

## Integration Points
Covers Mach-O input-file reading scheduler initialization.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
A build without threads can accidentally try to create worker threads or reject a benign setting inconsistently.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
The RUN line expected output is the sole build signal.
Additional signals: sample expected output: `REQUIRES: x86 && !thread_support`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o`; `RUN: not %lld --read-workers=1 %t.o -o /dev/null`.
