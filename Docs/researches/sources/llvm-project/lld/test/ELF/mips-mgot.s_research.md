# Research: sources/llvm-project/lld/test/ELF/mips-mgot.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-mgot.s` is an LLVM lld ELF lit regression test for global offset table layout, multi-GOT/XGOT layout pressure on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux` and verifies shared-object output, relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `GOT`, `GOT-NEXT`.
- Relocation names under test: `R_MIPS_REL32`, `R_MIPS_TLS_DTPMOD32`, `R_MIPS_TLS_TPREL32`, `R_MIPS_TLS_DTPREL32`.
- Assembly/linker data structures include sections `.text`, `.got`, `.tdata`, `.rel.dyn`, `.data` and directives `text`, `global`, `data`, `space`, `section`, `word`.
- Named symbol fixtures include `foo0`, `tls0`.
- Linker options exercised include `-shared`, `-r`, `--script`, `-N`.

## Control Flow

The file contains 12 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `mips-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Relocation names in the checks tie the assembly fixture to concrete ELF relocation enums and target relocation handlers.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed global offset table layout, multi-GOT/XGOT layout pressure contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Relocation assertions are sensitive to instruction encoding, addend pairing, sign extension, relaxation, and symbol visibility; small backend changes can shift bytes or relocation tables.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 12 RUN line(s) to complete with the expected exit status and all 81 checked output line(s) to match.
- Relocation-table, dynamic-relocation, or encoded-instruction observations are the main build signal for target relocation correctness.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
