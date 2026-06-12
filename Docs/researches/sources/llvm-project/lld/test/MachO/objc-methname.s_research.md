# Research: sources/llvm-project/lld/test/MachO/objc-methname.s

## Purpose
Checks that method names synthesized from selector references are emitted into `__TEXT,__objc_methname` and do not pollute ordinary `__cstring`. The file is a lit-style regression test for Synthetic ObjC method-name string placement.

## Important APIs/Data Structures
`__TEXT,__objc_methname`, `__TEXT,__cstring`, `_objc_msgSend`, `--no-deduplicate-strings`, and `llvm-otool -vs`. Source-local sections include `__TEXT,__objc_methname,cstring_literals`. Source-local symbols/directives include `_objc_msgSend`, `_main`.

## Control Flow
One input provides existing strings and another references a synthetic selector; the test links with and without duplicate string inputs and checks section dumps.
The RUN pipeline has 9 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-otool -vs __TEXT __objc_methname %t/duplicates | FileCheck %s --check-prefix=METHNAME`.

## Dependencies
Requires aarch64 plus `llvm-mc`, `%lld`, `llvm-otool`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%lld`, `llvm-otool`, `FileCheck`; split-file members: `strings.s`, `main.s`.

## Integration Points
Exercises CStringSection and ObjC selector/method-name synthesis in Mach-O output.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
A regression may emit selectors into the wrong string section or deduplicate method names inconsistently across object files.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`CSTRING` must contain only `existing-cstring`; `METHNAME` must contain `existing_methname` and `synthetic_methname`.
Additional signals: check prefixes: `CSTRING`, `METHNAME`; sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/strings.s -o %t/strings.o`.
