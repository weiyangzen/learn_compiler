# Research: sources/llvm-project/lld/test/ELF/loongarch-relax-tlsdesc.s

## Purpose
Exercises LoongArch relaxation behavior in ld.lld, checking that relaxable instruction sequences, relocations, and emitted metadata are rewritten or preserved as expected.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `opt`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_TLS_DESC64`, `R_LARCH_RELAX`, `R_LARCH_TLS_DESC_PC_HI20`, `R_LARCH_TLS_DESC_PC_LO12`, `R_LARCH_TLS_DESC_LD`, `R_LARCH_TLS_DESC_CALL`, `R_LARCH_TLS_TPREL64`.
- Section constructs include `.section .tbss,"awT",@nobits`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=loongarch64 -mattr=+relax a.s -o a.64.o; llvm-mc -filetype=obj -triple=loongarch64 -mattr=+relax c.s -o c.64.o`. The file contains 17 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `split-file`, `opt`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.
- TLS model transitions can silently change dynamic relocations, GOT/TLS descriptor layout, or call sequences, so both static and dynamic output checks matter.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 17 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
