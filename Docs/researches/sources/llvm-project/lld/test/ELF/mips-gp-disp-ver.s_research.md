# Research: sources/llvm-project/lld/test/ELF/mips-gp-disp-ver.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-gp-disp-ver.s` is an LLVM lld ELF lit regression test for MIPS GP-displacement setup on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: default checks only.
- Assembly/linker data structures include sections `.text` and directives `global`, `text`.
- Named symbol fixtures include `__start`.

## Control Flow

The file contains 2 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `lld ELF driver`
- `target triples `mips-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed MIPS GP-displacement setup contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 2 RUN line(s) to complete with the expected exit status and all 1 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
