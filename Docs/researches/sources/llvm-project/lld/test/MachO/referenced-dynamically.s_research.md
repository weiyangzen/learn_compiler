# Research: sources/llvm-project/lld/test/MachO/referenced-dynamically.s

## Purpose
Validates Mach-O symbol table flags for symbols marked as referenced dynamically. The file is a lit-style regression test for `referenced dynamically` symbol bit preservation.

## Important APIs/Data Structures
`.desc`/N_REF_TO_WEAK-like Mach-O symbol attributes as used in assembly, `llvm-readobj --syms`, and nlist flags. Source-local sections include `__TEXT,__text,regular,pure_instructions`. Source-local symbols/directives include `_main`, `___crashreporter_info__`.

## Control Flow
The test assembles a symbol with the dynamic-reference attribute, links, and checks the output symbol table flag state.
The RUN pipeline has 5 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` and finishes with `llvm-readobj --syms %t.dylib | FileCheck %s`.

## Dependencies
Uses `llvm-mc`, `%lld`, `llvm-readobj`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
Touches symbol attribute propagation from input nlists to output symbol tables.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Dropping the bit can affect dynamic lookup and compatibility with objects relying on Mach-O symbol descriptions.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck over `llvm-readobj --syms` confirms the flag is present.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o`; `RUN: %lld %t.o -lSystem -o %t.out`.
