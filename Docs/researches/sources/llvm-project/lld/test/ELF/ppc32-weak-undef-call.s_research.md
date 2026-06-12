# Research: sources/llvm-project/lld/test/ELF/ppc32-weak-undef-call.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc32-weak-undef-call.s` is an LLVM lld ELF lit regression test for weak undefined call handling on PowerPC32 ELF. It assembles or links focused fixtures for target triples `powerpc` and verifies shared-object output, PIE output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `STATIC`, `PIC`, `PIC-EMPTY`, `PIC-NEXT`.
- Assembly/linker data structures include sections `.text` and directives `weak`.
- Named symbol fixtures include `foo`.
- Linker options exercised include `-shared`, `-pie`, `-r`, `-N`.

## Control Flow

The file contains 7 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `powerpc``

## Integration Points

- PowerPC ELF target writer behavior for branch stubs, TLS models, GOT/PLT relocations, copy relocations, and ifunc handling depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed weak undefined call handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 7 RUN line(s) to complete with the expected exit status and all 5 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
