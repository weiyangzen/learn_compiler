# Research: sources/llvm-project/lld/test/MachO/special-symbol-ld-install-name.s

## Purpose
Checks special symbols that select or override dylib install names based on target platform/version. The file is a lit-style regression test for Special `ld$install_name$` directives.

## Important APIs/Data Structures
`ld$install_name$...` symbol names, `LC_ID_DYLIB`, `-install_name`, platform-version matching, and load-command dumps. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test links dylib variants with directive symbols and checks the emitted install name for matching and non-matching platform/version cases.
The RUN pipeline has 14 command lines; it starts with `rm -rf %t; split-file --no-leading-lines %s %t` and finishes with `llvm-otool -L %t/libfoo3.dylib | FileCheck --check-prefix=CASE3 %s`.

## Dependencies
Uses LLVM assembler/linker/dump tools and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-otool`, `FileCheck`; split-file members: `foo.s`, `libLDInstallName.tbd`, `libLDInstallNameInvalid.tbd`, `libLDInstallNameNew.tbd`.

## Integration Points
Covers special-symbol handling before dylib ID load-command emission.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Wrong matching can record an incompatible install name, affecting downstream link and runtime lookup.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck over dylib load commands validates the selected install name.
Additional signals: check prefixes: `CASE1`, `CASE2`, `CASE3`, `INVALID-VERSION`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file --no-leading-lines %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/foo.s -o %t/foo.o`.
