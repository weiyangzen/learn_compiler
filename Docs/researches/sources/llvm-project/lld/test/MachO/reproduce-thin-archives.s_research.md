# Research: sources/llvm-project/lld/test/MachO/reproduce-thin-archives.s

## Purpose
Checks `--reproduce` behavior for ordinary thin archive member references. The file is a lit-style regression test for Reproducer capture for thin archives.

## Important APIs/Data Structures
`--reproduce`, `llvm-ar csrT`, archive indexes, member object paths, and tar listing checks. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`, `_unused`.

## Control Flow
The test creates regular and thin archives, links with reproducer capture, then checks which archive files and external members appear.
The RUN pipeline has 11 command lines; it starts with `rm -rf %t.dir; split-file %s %t.dir` and finishes with `tar tf repro3.tar | FileCheck -DPATH='repro3/%:t.dir' %s`.

## Dependencies
Uses `split-file`, `llvm-mc`, `llvm-ar`, `%lld`, tar/listing commands, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `llvm-ar`, `%lld`, `FileCheck`; split-file members: `foo.s`, `unused.s`.

## Integration Points
Covers lld reproducer infrastructure for archive inputs.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
A reproducer that omits thin members cannot replay the original link.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Tar/listing FileCheck lines validate captured files.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t.dir; split-file %s %t.dir`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-macos %t.dir/foo.s -o %t.dir/foo.o`.
