# Research: sources/llvm-project/lld/test/ELF/ppc64-abi-version.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-abi-version.s` is an LLVM lld ELF lit regression test for 64-bit PC-relative relocation handling, PowerPC64 ABI version metadata on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le-unknown-linux` and verifies linked ELF output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `ERR1`, `ERR2`.
- Assembly/linker data structures include sections the default ELF sections and directives minimal assembler directives.

## Control Flow

The file contains 4 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `powerpc64le-unknown-linux``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed 64-bit PC-relative relocation handling, PowerPC64 ABI version metadata contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 4 RUN line(s) to complete with the expected exit status and all 3 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
