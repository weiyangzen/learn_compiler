# Research: sources/llvm-project/lld/test/MachO/pgo-warn-mismatch.ll

## Purpose
Ensures lld surfaces profile-guided optimization mismatch warnings when linking LLVM bitcode. The file is a lit-style regression test for PGO profile mismatch warning propagation through LTO.

## Important APIs/Data Structures
LLVM IR profile metadata, lld LTO invocation, warning diagnostics, and `FileCheck` on stderr. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The IR is assembled/linked with PGO-related metadata that intentionally mismatches expectations, and the test checks that the warning is emitted rather than swallowed.
The RUN pipeline has 6 command lines; it starts with `rm -rf %t && split-file %s %t` and finishes with `%lld -dylib --cs-profile-path=%t/cs.profdata --no-pgo-warn-mismatch %t/a.o -o /dev/null`.

## Dependencies
Uses `llvm-as`/bitcode tooling as scripted in RUN lines, `%lld`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-as`, `%lld`, `FileCheck`; split-file members: `a.ll`, `cs.proftext`.

## Integration Points
Covers Mach-O driver integration with LLVM LTO/PGO diagnostics.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Warnings can disappear when diagnostics cross the LTO boundary, or become fatal under the wrong driver mode.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Expected warning text in FileCheck is the primary signal.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t && split-file %s %t`; `RUN: llvm-as %t/a.ll -o %t/a.o`.
