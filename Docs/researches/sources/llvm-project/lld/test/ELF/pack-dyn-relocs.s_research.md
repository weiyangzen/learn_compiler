# Research: sources/llvm-project/lld/test/ELF/pack-dyn-relocs.s

## Purpose

`sources/llvm-project/lld/test/ELF/pack-dyn-relocs.s` is an LLVM lld ELF lit regression test for Android/glibc packed dynamic relocation formats on generic ELF. It assembles or links focused fixtures for target triples `armv7a-none-linux-gnueabi`, `aarch64-unknown-linux` and verifies shared-object output, PIE output, relocatable output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `not`.
- FileCheck prefixes: default checks only.
- Relocation names under test: `R_ARM_RELATIVE`, `R_ARM_ABS32`, `R_AARCH64_RELATIVE`, `R_AARCH64_ABS64`.
- Assembly/linker data structures include sections `.rel.dyn`, `.dynsym`, `.dynstr`, `.rela.dyn`, `.text`, `.data` and directives `data`, `balign`, `dc.a`, `byte`.
- Linker options exercised include `-shared`, `-pie`, `-r`, `--pack-dyn-relocs`, `-N`.

## Control Flow

The file contains 0 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`, `llvm-readelf`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `llvm-readelf`
- `FileCheck`
- `not`
- `lld ELF driver`
- `target triples `armv7a-none-linux-gnueabi`, `aarch64-unknown-linux``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed Android/glibc packed dynamic relocation formats contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Passing requires all 0 RUN line(s) to complete with the expected exit status and all 0 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
