# Research: sources/llvm-project/lld/test/MachO/tapi-rpath.s

## Purpose
Tests that a TAPI framework can reexport or reference a private framework discovered through framework-relative rpaths/symlinks. The file is a lit-style regression test for TAPI framework rpath and private framework lookup.

## Important APIs/Data Structures
TAPI framework documents, `-framework`, `-F`, symlinked framework versions, public/private framework paths, and bind-table checks. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
The test creates a Developer framework and a PrivateFrameworks dependency, symlinks versioned framework names, links a test object against Developer, and checks binds for public and core functions.
The RUN pipeline has 6 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --bind --no-show-raw-insn -d %t/test | FileCheck %s`.

## Dependencies
Requires aarch64, skips Windows for rpath/symlink support, and uses `split-file`, `ln -s`, `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; UNSUPPORTED: system-windows; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `Developer/Library/Frameworks/Developer.framework/Versions/A/Developer`, `Developer/Library/PrivateFrameworks/DeveloperCore.framework/Versions/A/DeveloperCore`, `test.s`.

## Integration Points
Covers framework search paths, TAPI reexport/private dependency lookup, and rpath-like resolution.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Path handling mistakes can miss private framework dependencies or bind symbols to the wrong install name.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Bind table checks for `Developer _funcPublic` and `Developer _funcCore` validate the behavior.
Additional signals: sample expected output: `REQUIRES: aarch64`; `UNSUPPORTED: system-windows`; `RUN: rm -rf %t; split-file %s %t`.
