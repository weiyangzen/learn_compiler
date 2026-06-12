# Research: sources/llvm-project/lld/test/MachO/t.s

## Purpose
Tests that lld prints all loaded input files, including archive members, bitcode files, dylibs, and implicit libSystem, when `-t` is enabled. The file is a lit-style regression test for Trace option `-t` output.

## Important APIs/Data Structures
`-t`, archive member extraction, bitcode input, dylib input, libSystem discovery, and FileCheck DAG matching. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `__Z3foo`, `_bar`, `_main`.

## Control Flow
The test builds a dylib, archive, bitcode object, and main object, links with `-t`, and checks trace output for every loaded input.
The RUN pipeline has 8 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `%lld %t/main.o %t/baz.o %t/bar.a %t/libfoo.dylib -lSystem -o /dev/null -t | FileCheck -DPATH='%t' %s`.

## Dependencies
Requires x86 and uses `split-file`, `llvm-mc`, `llvm-ar`, `llvm-as`, `%lld`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-ar`, `llvm-as`, `FileCheck`; split-file members: `foo.s`, `bar.s`, `baz.ll`, `main.s`.

## Integration Points
Covers driver tracing and input-file loading paths.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Trace output omissions make link debugging harder and may hide changes in archive extraction behavior.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`CHECK-DAG` lines for each expected input path validate the trace.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/foo.o %t/foo.s`.
