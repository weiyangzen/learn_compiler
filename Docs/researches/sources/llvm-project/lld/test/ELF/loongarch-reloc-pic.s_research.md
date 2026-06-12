# Research: sources/llvm-project/lld/test/ELF/loongarch-reloc-pic.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `split-file`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_32`, `R_LARCH_64`, `R_LARCH_RELATIVE`.
- Section constructs include `.data`.
- Notable linkage/visibility attributes: `hidden`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t; llvm-mc --filetype=obj --triple=loongarch32 %t/32.s -o %t/32.o; llvm-mc --filetype=obj --triple=loongarch64 %t/64.s -o %t/64.o`. The file contains 9 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `split-file`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 9 directive(s).
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
