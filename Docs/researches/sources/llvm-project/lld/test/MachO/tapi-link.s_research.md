# Research: sources/llvm-project/lld/test/MachO/tapi-link.s

## Purpose
Tests binding, weak binding, C++/framework/system stubs, nested and reexported TAPI documents, and architecture compatibility fallback. The file is a lit-style regression test for Comprehensive TAPI stub linking.

## Important APIs/Data Structures
TAPI `.tbd` documents, `-lSystem`, `-lc++`, `-framework`, weak imports, thread-local weak symbols, reexports, `LD_DYLIB_CPU_SUBTYPES_MUST_MATCH`, and bind-table dumps. Source-local sections include `__TEXT,__text`. Source-local symbols/directives include `_main`.

## Control Flow
The test creates local tbd files, links an executable with system/framework/stub inputs, checks bind and weak-bind tables, repeats with x86_64h compatibility, checks exact-match failure, and tests nested reexports.
The RUN pipeline has 13 command lines; it starts with `split-file %s %t --no-leading-lines` and finishes with `FileCheck --check-prefixes=LOAD,LOAD-REEXPORT %s`.

## Dependencies
Requires x86 and uses `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-otool`; split-file members: `test.s`, `libNested.tbd`, `libReexportNested.tbd`, `libTlvWeak.tbd`.

## Integration Points
Covers TAPI parser integration, DylibFile symbol import flags, reexport traversal, and architecture compatibility policy.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
TAPI metadata bugs can misclassify weak/TLV symbols or resolve through the wrong reexport provider.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Bind/weak-bind FileCheck prefixes and `INCOMPATIBLE` diagnostics validate the matrix.
Additional signals: check prefixes: `LOAD`, `LOAD,LOAD-REEXPORT`; sample expected output: `REQUIRES: x86`; `RUN: split-file %s %t --no-leading-lines`; `RUN: llvm-mc -filetype obj -triple x86_64-apple-darwin %t/test.s -o %t/test.o`.
