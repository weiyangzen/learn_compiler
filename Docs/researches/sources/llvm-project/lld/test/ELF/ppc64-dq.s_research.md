# Research: sources/llvm-project/lld/test/ELF/ppc64-dq.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc64-dq.s` is an LLVM lld ELF lit regression test for 64-bit PC-relative relocation handling, PowerPC64 DQ-form relocation handling on PowerPC64 ELF. It assembles or links focused fixtures for target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`.
- Assembly/linker data structures include sections the default ELF sections and directives `global`, `p2align`, `type`, `Lgep`, `Llep`, `localentry`, `comm`.
- Named symbol fixtures include `test`.
- Linker options exercised include `-N`.

## Control Flow

The file contains 6 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `powerpc64le-unknown-linux`, `powerpc64-unknown-linux``

## Integration Points

- PowerPC64 target writer behavior for TOC, stubs, TLS, local entry, branch reach, PLT/GOT, and ABI metadata depending on the fixture.

## Risks

- The fixture is intentionally narrow: it protects the observed 64-bit PC-relative relocation handling, PowerPC64 DQ-form relocation handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 6 RUN line(s) to complete with the expected exit status and all 6 checked output line(s) to match.
