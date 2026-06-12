# Research: sources/llvm-project/lld/test/MachO/static-link.s

## Purpose
Smoke-tests linking an executable against a static archive and resolving a referenced data symbol. The file is a lit-style regression test for Static archive link resolution.

## Important APIs/Data Structures
Darwin static archive lookup, `-L`, `-l`, `llvm-ar`, relocation against `_goodbye_world`, and disassembly/symbol dumps. Source-local sections include `__TEXT,__text`. Source-local symbols/directives include `_main`.

## Control Flow
The test builds `libgoodbye.a`, assembles a main object, links with `-lgoodbye`, and checks that `_main` references the archive-provided cstring symbol.
The RUN pipeline has 6 command lines; it starts with `mkdir -p %t` and finishes with `llvm-objdump --syms -d -r %t/test | FileCheck %s`.

## Dependencies
Requires x86 and uses `%p/Inputs/libgoodbye.s`, `llvm-mc`, `llvm-ar`, `%lld`, `llvm-objdump`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `llvm-ar`, `%lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
Covers basic archive search and relocation application in Mach-O.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Archive search order or symbol extraction regressions would show up as unresolved symbols or wrong RIP-relative relocation.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Symbol table and disassembly checks confirm `_goodbye_world` is linked and referenced.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: mkdir -p %t`; `RUN: llvm-mc -filetype obj -triple x86_64-apple-darwin %p/Inputs/libgoodbye.s -o %t/goodby`.
