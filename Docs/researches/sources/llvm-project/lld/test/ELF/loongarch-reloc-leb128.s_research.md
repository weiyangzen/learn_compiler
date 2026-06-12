# Research: sources/llvm-project/lld/test/ELF/loongarch-reloc-leb128.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_ADD_ULEB128`, `R_LARCH_SUB_ULEB128`.
- Section constructs include `.rodata+0x0): extra space for uleb128`, `.section .text.w,"axR"`, `.section .text.x,"ax"`, `.section .gcc_except_table,"a"`, `.section .debug_rnglists`, `.section .debug_loclists`, `.text`, `.rodata`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-mc --filetype=obj --triple=loongarch64 --mattr=+relax a.s -o a.o; llvm-readobj -r -x .gcc_except_table -x .debug_rnglists -x .debug_loclists a.o | FileCheck %s --check-prefix=REL`. The file contains 7 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `split-file`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 7 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- Diagnostic signal includes expected failure, error, or warning output.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
