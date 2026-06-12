# Research: sources/llvm-project/lld/test/ELF/pack-dyn-relocs-ifunc.s

## Purpose

`sources/llvm-project/lld/test/ELF/pack-dyn-relocs-ifunc.s` is an LLVM lld ELF lit regression test for Android/glibc packed dynamic relocation formats, indirect function relocation handling on generic ELF. It assembles or links focused fixtures for target triples `aarch64-linux-android` and verifies shared-object output, PIE output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`.
- Lit constraints: `REQUIRES: aarch64`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `ASM`, `ASM-NEXT`, `STATIC`.
- Relocation names under test: `R_AARCH64_RELATIVE`, `R_AARCH64_JUMP_SLOT`, `R_AARCH64_IRELATIVE`.
- Assembly/linker data structures include sections `.rela.plt`, `.text`, `.data` and directives `text`, `type`, `globl`, `data`, `balign`, `quad`.
- Named symbol fixtures include `foo`, `_start`, `bar`.
- Linker options exercised include `-shared`, `-pie`, `-r`, `--pack-dyn-relocs`, `-z`, `-N`.

## Control Flow

The file contains 10 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test splits embedded auxiliary inputs; assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`, `llvm-readelf`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `llvm-readelf`
- `llvm-objdump`
- `FileCheck`
- `split-file`
- `lld ELF driver`
- `target triples `aarch64-linux-android``

## Integration Points

- Generic lld ELF script parsing, layout, dynamic relocation, note, symbol, program-header, and diagnostic paths depending on the fixture.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed Android/glibc packed dynamic relocation formats, indirect function relocation handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: aarch64`.
- Passing requires all 10 RUN line(s) to complete with the expected exit status and all 16 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
