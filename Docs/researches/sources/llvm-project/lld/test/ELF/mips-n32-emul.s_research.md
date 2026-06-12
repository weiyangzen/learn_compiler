# Research: sources/llvm-project/lld/test/ELF/mips-n32-emul.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-n32-emul.s` is an LLVM lld ELF lit regression test for MIPS N32 ABI handling on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux` and verifies linked ELF output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `CHECK`.
- Assembly/linker data structures include sections `.text` and directives `text`, `global`.
- Named symbol fixtures include `__start`.
- Linker options exercised include `-N`.

## Control Flow

The file contains 2 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `mips-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed MIPS N32 ABI handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 2 RUN line(s) to complete with the expected exit status and all 2 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
