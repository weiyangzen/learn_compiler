# Research: sources/llvm-project/lld/test/MachO/objc-uses-custom-personality.s

## Purpose
Ensures `-ObjC` loads archive members needed by ObjC metadata and preserves/resolves a local custom exception personality referenced from the combined object. The file is a lit-style regression test for Archive ObjC loading with a custom personality routine.

## Important APIs/Data Structures
`-ObjC`, archive scanning, `--start-lib/--end-lib`, compact unwind/personality references in YAML object data, and `llvm-objdump --syms`. Source-local sections include `__TEXT,__text`. Source-local symbols/directives include `_my_personality`.

## Control Flow
The test assembles a file defining `_my_personality`, builds a YAML object containing ObjC metadata and a reference to that personality, archives them, links with `-ObjC`, repeats with start-lib, and checks the output symbol table.
The RUN pipeline has 8 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-objdump --macho --syms %t/a.dylib | FileCheck %s`.

## Dependencies
Requires x86 and depends on `llvm-mc`, `yaml2obj`, `llvm-ar`, `%no-arg-lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `yaml2obj`, `llvm-ar`, `%no-arg-lld`, `llvm-objdump`, `FileCheck`; split-file members: `defined.s`, `combined.yaml`.

## Integration Points
Targets interaction among ObjC archive member forcing, symbol resolution, and unwind/personality metadata.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Archive loading order can miss the defining member if only ObjC symbols are considered; start-lib must match archive semantics.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
The output symbol table must contain local function `_my_personality` in `__TEXT,__text`.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-iossimulator %t/defined.s -o %t/defined.o`.
