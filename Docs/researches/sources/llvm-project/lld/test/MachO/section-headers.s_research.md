# Research: sources/llvm-project/lld/test/MachO/section-headers.s

## Purpose
Checks emitted section names, segment names, attributes, offsets, and alignments for representative input sections. The file is a lit-style regression test for Mach-O section header emission.

## Important APIs/Data Structures
Mach-O section headers, custom `.section` directives, `llvm-objdump --macho --section-headers`, and FileCheck. Source-local sections include `__TEXT,__cstring`, `__TEXT,maxlen_16ch_name`. Source-local symbols/directives include `_main`.

## Control Flow
The test assembles several sections, links, dumps section headers, and checks their metadata in order.
The RUN pipeline has 3 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` and finishes with `llvm-readobj --section-headers --macho-segment %t | FileCheck %s`.

## Dependencies
Uses `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
Covers OutputSection creation and serialization.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Header regressions can affect tooling, dyld behavior, and section lookup by name.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck over the section-header dump is the primary signal.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o`; `RUN: %lld -o %t %t.o`.
