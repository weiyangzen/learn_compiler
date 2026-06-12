# Research: sources/llvm-project/lld/test/ELF/loongarch-tlsdesc-gd-mixed.s

## Purpose
Exercises LoongArch TLS relocation handling in ld.lld, covering code sequences and dynamic/static relocation forms for this TLS model.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/features: `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_TLS_DESC64`, `R_LARCH_TLS_DTPMOD64`, `R_LARCH_TLS_DTPREL64`.
- Section constructs include `.section .tbss,"awT",@nobits`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=loongarch64 %s -o %t.o; ld.lld -shared %t.o -o %t.so; llvm-readobj -r %t.so | FileCheck %s --check-prefix=RELA`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.
- TLS model transitions can silently change dynamic relocations, GOT/TLS descriptor layout, or call sequences, so both static and dynamic output checks matter.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 3 directive(s).
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
