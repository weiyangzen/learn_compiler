# Research: sources/llvm-project/lld/test/MachO/private-extern.s

## Purpose
Tests how `.private_extern`, exported symbols, undefined references, and dynamic symbol tables are represented in Mach-O outputs. The file is a lit-style regression test for Private extern symbol visibility.

## Important APIs/Data Structures
`.private_extern`, `-exported_symbol`, `-unexported_symbol`, `llvm-readobj --syms --macho-dysymtab`, and symbol visibility flags. Source-local sections include `__TEXT,__cstring`. Source-local symbols/directives include `_foo`, `_bar`.

## Control Flow
The test assembles objects with public and private extern definitions, links variants, and checks symbol table/dysymtab classifications and diagnostics.
The RUN pipeline has 51 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-nm -m %t/cspcsp | FileCheck --check-prefix=COMMON-NONEXTERNAL %s`.

## Dependencies
Requires x86 and uses `llvm-mc`, `%lld`, `llvm-readobj`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-nm`; split-file members: `basics.s`, `strong-globl.s`, `weak-globl.s`, `strong-private.s`, `weak-private.s`, `comm-small.s`, `comm-large.s`, `comm-small-private.s`, plus 1 more.

## Integration Points
Touches SymbolTable visibility decisions and Mach-O nlist/dysymtab emission.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Private extern mishandling can export hidden APIs or break references that expect external linkage during the link.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck over symbol tables confirms private extern flags and external symbol ranges.
Additional signals: check prefixes: `COMMON-EXTERNAL`, `COMMON-NONEXTERNAL`, `EXPORTS`, `EXPORTS-NM`, `EXTERNAL`, `NONEXTERNAL`, `WEAK-EXTERNAL`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-macos \`.
