# Research: sources/llvm-project/lld/test/ELF/multiple-cu.s

## Purpose

`sources/llvm-project/lld/test/ELF/multiple-cu.s` is an LLVM lld ELF lit regression test for debug information across multiple compile units on generic ELF. It assembles or links focused fixtures for target triples `x86_64-pc-linux` and verifies relocatable output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Lit constraints: `REQUIRES: x86`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- Assembly/linker data structures include sections `.debug_abbrev`, `.debug_info`, `.debug_line` and directives `globl`, `file`, `loc`, `section`, `byte`, `long`, `Lbegin0`, `short`, `Lend0`.
- Named symbol fixtures include `_start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 4 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: x86`
- `llvm-mc`
- `ld.lld`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `x86_64-pc-linux``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed debug information across multiple compile units contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: x86`.
- Passing requires all 4 RUN line(s) to complete with the expected exit status and all 5 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
