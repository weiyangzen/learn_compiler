# Research: sources/llvm-project/lld/test/MachO/special-symbol-ld-previous.s

## Purpose
Tests special symbols that describe previous install names or compatibility aliases for dylibs. The file is a lit-style regression test for Special `ld$previous$` directives.

## Important APIs/Data Structures
`ld$previous$...` symbol names, dylib load commands, platform/version matching, and diagnostics/dump checks. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test builds dylibs with previous-name directive symbols, links consumers or dumps load commands, and checks expected previous-name behavior.
The RUN pipeline has 20 command lines; it starts with `rm -rf %t; split-file --no-leading-lines %s %t` and finishes with `-platform_version macos 11.0.0 11.0.0 2>&1 | FileCheck --check-prefix=INVALID-VERSION %s`.

## Dependencies
Uses `llvm-mc`, `%lld`, dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-otool`; split-file members: `ref_xxx.s`, `ref_ySyy.s`, `ref_zzz.s`, `libLDPreviousInstallName.tbd`, `libLDPreviousInstallName-Symbol.tbd`, `libLDPreviousInvalid.tbd`.

## Integration Points
Covers special-symbol parsing and metadata emission for ld64 compatibility.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Incorrect previous-name metadata can break compatibility for clients expecting old install names.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck prefixes on load-command/symbol output confirm version-gated behavior.
Additional signals: check prefixes: `CASE1`, `CASE2`, `CASE3`, `CASE4-NO`, `CASE4-YES`, `CASE5`, `INVALID-VERSION`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file --no-leading-lines %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/ref_xxx.s -o %t/ref_xxx.o`.
