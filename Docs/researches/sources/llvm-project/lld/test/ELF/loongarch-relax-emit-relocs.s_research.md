# Research: sources/llvm-project/lld/test/ELF/loongarch-relax-emit-relocs.s

## Purpose
Exercises LoongArch relaxation behavior in ld.lld, checking that relaxable instruction sequences, relocations, and emitted metadata are rewritten or preserved as expected.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_PCADD_HI20`, `R_LARCH_RELAX`, `R_LARCH_PCADD_LO12`, `R_LARCH_GOT_PCADD_HI20`, `R_LARCH_GOT_PCADD_LO12`, `R_LARCH_PCREL20_S2`, `R_LARCH_B26`, `R_LARCH_TLS_LE_HI20`, `R_LARCH_TLS_LE_LO12`, `R_LARCH_TLS_GD_PCADD_HI20`, `R_LARCH_TLS_GD_PCADD_LO12`, `R_LARCH_TLS_LD_PCADD_HI20`.
- Section constructs include `.section .tbss,"awT",@nobits`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-mc --filetype=obj --triple=loongarch32 --mattr=+relax %s -o %t.32.o; llvm-mc --filetype=obj --triple=loongarch64 --mattr=+relax --defsym ELF64=1 %s -o %t.64.o; ld.lld -Ttext=0x10000 -section-start=.got=0x20000 --emit-relocs %t.32.o -o %t.32`. The file contains 10 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 10 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECKR`, `CHECKR-NEXT`.
- Disassembly checks verify exact machine-code relaxation or relocation results.
