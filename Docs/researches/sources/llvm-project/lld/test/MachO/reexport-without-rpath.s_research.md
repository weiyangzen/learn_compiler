# Research: sources/llvm-project/lld/test/MachO/reexport-without-rpath.s

## Purpose
Checks failure and success cases when reexport dependencies are or are not discoverable without `-rpath`. The file is a lit-style regression test for Re-exported dylib discovery without rpath.

## Important APIs/Data Structures
dylib search paths, install names, reexport load commands, unresolved dependency diagnostics, and bind checks. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
The test builds a small reexport dependency graph, invokes lld with path combinations lacking rpath, and verifies expected diagnostics or link results.
The RUN pipeline has 6 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --bind --no-show-raw-insn -d %t/test | FileCheck %s`.

## Dependencies
Uses `llvm-mc`, `%lld`, filesystem setup, dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; UNSUPPORTED: system-windows; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `Developer/Library/Frameworks/Developer.framework/Versions/A/Developer`, `Developer/Library/PrivateFrameworks/DeveloperCore.framework/Versions/A/DeveloperCore`, `Developer/usr/lib/libDeveloperSupport.tbd`, `test.s`.

## Integration Points
Covers loader search policy in the linker, distinct from runtime dyld search.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Search policy drift can make links host-dependent or accept binaries that cannot resolve their reexports.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Negative FileCheck diagnostics and positive bind/load-command checks mark the paths.
Additional signals: sample expected output: `REQUIRES: aarch64`; `UNSUPPORTED: system-windows`; `RUN: rm -rf %t; split-file %s %t`.
