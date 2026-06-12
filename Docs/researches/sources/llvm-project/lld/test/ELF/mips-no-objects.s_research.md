# Research: sources/llvm-project/lld/test/ELF/mips-no-objects.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-no-objects.s` is an LLVM lld ELF lit regression test for missing object diagnostics on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux` and verifies shared-object output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections the default ELF sections and directives minimal assembler directives.
- Linker options exercised include `-shared`, `-r`.

## Control Flow

The file contains 4 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `lld ELF driver`
- `target triples `mips-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.

## Risks

- The fixture is intentionally narrow: it protects the observed missing object diagnostics contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 4 RUN line(s) to complete with the expected exit status and all 1 checked output line(s) to match.
