# Research: sources/llvm-project/lld/test/ELF/mips-non-zero-gp0.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-non-zero-gp0.s` is an LLVM lld ELF lit regression test for mips non zero gp0 linker behavior on MIPS ELF. It assembles or links focused fixtures for the MIPS ELF backend selected by the assembled object or linker arguments and verifies relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `GPVAL`, `ADDEND32`, `ADDEND32-NEXT`, `ADDEND64`.
- Assembly/linker data structures include sections `.text`, `.rodata` and directives minimal assembler directives.
- Linker options exercised include `-r`, `-z`, `-N`.

## Control Flow

The file contains 7 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test links them with `ld.lld` under the options being tested; inspects the result with `llvm-readobj`, `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `ld.lld`
- `llvm-readobj`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `the MIPS ELF backend selected by the assembled object or linker arguments`

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed mips non zero gp0 linker behavior contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 7 RUN line(s) to complete with the expected exit status and all 8 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
