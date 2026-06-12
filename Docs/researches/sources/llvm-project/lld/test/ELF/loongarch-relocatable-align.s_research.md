# Research: sources/llvm-project/lld/test/ELF/loongarch-relocatable-align.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `opt`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `loongarch64`, `loongarch32`.
- Relocation/data interfaces under test: `R_LARCH_PCALA_HI20`, `R_LARCH_RELAX`, `R_LARCH_PCALA_LO12`, `R_LARCH_ALIGN`.
- Section constructs include `.text' at offset {{.*}} contains 7 entries:`, `.text' {{.*}} contains 6 entries:`, `.section .text1,"ax"`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=loongarch64 -mattr=+relax a.s -o a.o; llvm-mc -filetype=obj -triple=loongarch64 -mattr=+relax --defsym ELF64=1 b.s -o b.o`. The file contains 22 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`, `opt`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 22 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK-REL`, `CHECK32`, `CHECK32-NEXT`, `CHECK32-EMPTY`, `CHECKC`, `CHECKC-NEXT`, `CHECKC-EMPTY`, `CHECK3-REL`, `CHECK3-REL-NEXT`.
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
