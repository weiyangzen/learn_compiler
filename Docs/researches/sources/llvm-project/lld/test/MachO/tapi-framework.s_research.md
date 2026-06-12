# Research: sources/llvm-project/lld/test/MachO/tapi-framework.s

## Purpose
Smoke-tests linking against a system framework using `.tbd` information and recording the used dylib path. The file is a lit-style regression test for Framework resolution through TAPI stubs.

## Important APIs/Data Structures
`-framework CoreFoundation`, TAPI stub resolution, `llvm-objdump --macho --dylibs-used`, and framework install paths. Source-local sections include `__TEXT,__text`. Source-local symbols/directives include `_main`.

## Control Flow
A minimal object is linked with CoreFoundation and the output dylib-used list is checked.
The RUN pipeline has 4 command lines; it starts with `mkdir -p %t` and finishes with `llvm-objdump --macho --dylibs-used %t/test | FileCheck %s`.

## Dependencies
Requires x86 and uses `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
Covers framework search and TAPI-backed DylibFile creation.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Framework lookup regressions break common Darwin command lines.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
The dylibs-used dump must include `/System/Library/Frameworks/CoreFoundation.framework/CoreFoundation`.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: mkdir -p %t`; `RUN: llvm-mc -filetype obj -triple x86_64-apple-darwin %s -o %t/test.o`.
