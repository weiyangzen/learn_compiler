# Research: sources/llvm-project/lld/test/MachO/rpath.s

## Purpose
Tests `-rpath` handling and emitted Mach-O load commands. The file is a lit-style regression test for `LC_RPATH` load-command emission.

## Important APIs/Data Structures
`-rpath`, `LC_RPATH`, `llvm-objdump --macho --all-headers` or `llvm-otool -l`, and FileCheck. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
A minimal object is linked with one or more rpath options and headers are dumped to validate recorded path strings.
The RUN pipeline has 8 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` and finishes with `llvm-objdump --macho --all-headers %t-dup | FileCheck %s --check-prefix=DEDUP`.

## Dependencies
Uses `llvm-mc`, `%lld`, dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
Covers driver option storage and load-command writer behavior.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Missing or malformed rpaths can break runtime dylib lookup even when link-time resolution succeeds.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck verifies each expected `LC_RPATH` command/path.
Additional signals: check prefixes: `DEDUP`, `FATAL`; sample expected output: `REQUIRES: x86`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o`; `RUN: %lld -o %t %t.o`.
