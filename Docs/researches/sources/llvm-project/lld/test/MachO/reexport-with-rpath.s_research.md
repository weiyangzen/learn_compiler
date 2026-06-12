# Research: sources/llvm-project/lld/test/MachO/reexport-with-rpath.s

## Purpose
Ensures re-exported dylibs can be found through supplied `-rpath` search paths. The file is a lit-style regression test for Re-exported dylib discovery with rpath.

## Important APIs/Data Structures
`-rpath`, `LC_RPATH`, `LC_REEXPORT_DYLIB`, install names, dylib search, and bind checks. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_c_func`, `_b_func`, `_a_func`, `_main`.

## Control Flow
The test builds a dylib graph, links with rpath-enabled discovery, and checks load commands and symbol binding.
The RUN pipeline has 12 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `%lld %t/main.o  -L%t/aa/two/three -lAee -o %t/a.out -rpath %t/aa -rpath %t/bb -rpath %t/cc`.

## Dependencies
Uses `llvm-mc`, `%lld`, `llvm-objdump`/`llvm-otool`, filesystem setup, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`; split-file members: `c.s`, `b.s`, `a.s`, `main.s`.

## Integration Points
Covers dependent dylib resolution and runtime path handling.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Incorrect search order can fail to locate reexports or record an unusable install name.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Checked load commands/bind table demonstrate successful rpath-based reexport resolution.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: mkdir -p %t/cc/two/three`.
