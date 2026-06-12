# Research: sources/llvm-project/lld/test/ELF/mips-micro-relocs.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-micro-relocs.s` is an LLVM lld ELF lit regression test for microMIPS encodings and cross-mode calls on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux`, `mipsel-unknown-linux` and verifies linked ELF output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `ASM`, `EB`, `EB-NEXT`, `EL`, `EL-NEXT`, `ASM-NEXT`, `ELF`.
- Relocation names under test: `R_MICROMIPS_HI16`, `R_MICROMIPS_LO16`, `R_MICROMIPS_CALL16`, `R_MICROMIPS_GOT16`, `R_MICROMIPS_PC7_S1`, `R_MICROMIPS_PC10_S1`, `R_MICROMIPS_PC16_S1`, `R_MIPS_GPREL32`, `R_MIPS_32`.
- Assembly/linker data structures include sections `.text`, `.plt`, `.data`, `.got`, `.debug_info` and directives `text`, `set`, `global`, `data`, `gpword`, `section`, `word`.
- Named symbol fixtures include `micromips`, `__start`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 21 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readelf`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `mips-unknown-linux`, `mipsel-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed microMIPS encodings and cross-mode calls contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 21 RUN line(s) to complete with the expected exit status and all 23 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
