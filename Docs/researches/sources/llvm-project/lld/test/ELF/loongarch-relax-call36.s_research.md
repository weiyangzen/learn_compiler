# Research: sources/llvm-project/lld/test/ELF/loongarch-relax-call36.s

## Purpose
Exercises LoongArch relaxation behavior in ld.lld, checking that relaxable instruction sequences, relocations, and emitted metadata are rewritten or preserved as expected.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_CALL36`.
- Section constructs include `.text  {{0*}}0000001c _start`, `.text  {{0*}}00000000 _start_end`, `.section .mid,"ax",@progbits`, `.section .mid2,"ax",@progbits`, `.section .high,"ax",@progbits`, `.text 0x10000 : { *(.text) }`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=loongarch64 -mattr=+relax a.s -o a.64.o; llvm-mc -filetype=obj -triple=loongarch64 -mattr=+relax b.s -o b.64.o`. The file contains 8 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 8 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
