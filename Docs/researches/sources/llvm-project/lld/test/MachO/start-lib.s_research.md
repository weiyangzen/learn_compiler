# Research: sources/llvm-project/lld/test/MachO/start-lib.s

## Purpose
Tests lazy loading semantics for object and bitcode inputs grouped by `--start-lib`/`--end-lib`, including filelists and common symbols. The file is a lit-style regression test for `--start-lib/--end-lib` archive-like input groups.

## Important APIs/Data Structures
`--start-lib`, `--end-lib`, `-filelist`, `-u`, `-why_load`, `-t`, LLVM bitcode inputs, common symbols, and symbol resolution. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`, `_foo`, `_bar`.

## Control Flow
The test links grouped objects first without unresolved references, then with forced undefineds and references that should load selected members, comparing trace/why-load output.
The RUN pipeline has 37 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-readobj -s %t/out | FileCheck --check-prefix=ALL-LOAD %s`.

## Dependencies
Requires x86 and uses `split-file`, `llvm-mc`, `llvm-as`, `%lld`, `llvm-readobj`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `llvm-as`, `%lld`, `count`, `llvm-readobj`, `FileCheck`; split-file members: `main.s`, `calls-foo.s`, `1.s`, `2.s`, `common.s`, `1.ll`, `2.ll`.

## Integration Points
Covers ArchiveFile-like lazy semantics for loose input groups.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Eager loading bloats outputs; lazy under-loading leaves symbols unresolved or changes archive compatibility.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`count 0`, trace/why-load FileCheck prefixes, and symbol absence/presence checks are the signals.
Additional signals: check prefixes: `ALL-LOAD`, `BITCODE`, `BITCODE2`, `BITCODE2WHY`, `BITCODE3`, `BITCODE3WHY`, `CHECK2`, `CHECK2WHY`, `CHECK3`, `CHECK3WHY`, plus 4 more; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/main.s -o %t/main.o`.
