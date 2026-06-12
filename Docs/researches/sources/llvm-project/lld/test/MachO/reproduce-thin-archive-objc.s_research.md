# Research: sources/llvm-project/lld/test/MachO/reproduce-thin-archive-objc.s

## Purpose
Ensures `--reproduce` captures thin archive members needed by `-ObjC` archive extraction. The file is a lit-style regression test for Reproducer capture for thin archive ObjC links.

## Important APIs/Data Structures
`--reproduce`, thin archives, `-ObjC`, tar reproducer contents, and archive member paths. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `SYM`.

## Control Flow
The test builds thin archives containing ObjC-relevant objects, links with reproducer output, and inspects the archive/tar manifest.
The RUN pipeline has 7 command lines; it starts with `rm -rf %t && mkdir %t && cd %t` and finishes with `%lld main.o unused.a -ObjC --no-warn-thin-archive-missing-members 2>&1 | count 0`.

## Dependencies
Uses `llvm-mc`, `llvm-ar` thin archive mode, `%lld`, archive/tar checking utilities in RUN lines, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `llvm-ar`, `FileCheck`, `%lld`, `count`.

## Integration Points
Covers Reproduce.cpp input capture for archive members loaded because of ObjC scanning.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Thin archives reference external member paths; missing captures make reproducers non-self-contained.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck/count checks over reproducer contents confirm all required files were recorded.
Additional signals: check prefixes: `WARN`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t && mkdir %t && cd %t`; `RUN: sed s/SYM/_main/   %s | llvm-mc -filetype=obj -triple=x86_64-apple-macos -o main.o`.
