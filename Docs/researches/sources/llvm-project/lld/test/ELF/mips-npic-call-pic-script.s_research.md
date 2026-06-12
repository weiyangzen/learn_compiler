# Research: sources/llvm-project/lld/test/ELF/mips-npic-call-pic-script.s

## Purpose

`sources/llvm-project/lld/test/ELF/mips-npic-call-pic-script.s` is an LLVM lld ELF lit regression test for MIPS non-PIC to PIC call diagnostics on MIPS ELF. It assembles or links focused fixtures for target triples `mips-unknown-linux` and verifies relocatable output with FileCheck assertions.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Lit constraints: `REQUIRES: mips`.
- FileCheck prefixes: `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`, `ORPH1`, `ORPH1-EMPTY`, `ORPH1-NEXT`, `ORPH2`, `ORPH2-EMPTY`, `ORPH2-NEXT`.
- Assembly/linker data structures include sections `.text` and directives `text`, `globl`.
- Named symbol fixtures include `__start`.
- Linker options exercised include `-r`, `--script`, `-N`.

## Control Flow

The file contains 17 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-objdump`; matches stable textual observations through FileCheck prefixes.

## Dependencies

- `REQUIRES: mips`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `lld ELF driver`
- `target triples `mips-unknown-linux``

## Integration Points

- MIPS target-specific relocation evaluation, GOT/GP/TLS handling, PLT generation, ABI metadata, and microMIPS mode transitions where present.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.

## Risks

- The fixture is intentionally narrow: it protects the observed MIPS non-PIC to PIC call diagnostics contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Disassembly-based checks can be affected by harmless formatting changes or instruction-alias selection, so stable FileCheck patterns are important.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: mips`.
- Passing requires all 17 RUN line(s) to complete with the expected exit status and all 139 checked output line(s) to match.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
