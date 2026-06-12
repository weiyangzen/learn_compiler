# Research: sources/llvm-project/lld/test/ELF/loongarch-tls-le.s

## Purpose
Exercises LoongArch TLS relocation handling in ld.lld, covering code sequences and dynamic/static relocation forms for this TLS model.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_TLS_LE_HI20`, `R_LARCH_TLS_LE_LO12`, `R_LARCH_TLS_LE_HI20_R`, `R_LARCH_TLS_LE_LO12_R`.
- Section constructs include `.text`, `.section .tbss,"awT",@nobits`.

## Control flow
- The lit flow begins with `llvm-mc --filetype=obj --triple=loongarch32 --defsym ELF32=1 %s -o %t.32.o; llvm-mc --filetype=obj --triple=loongarch32 --defsym ELF32=1 -mattr=+relax %s -o %t.32.relax.o; llvm-mc --filetype=obj --triple=loongarch64 %s -o %t.64.o`. The file contains 14 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.
- TLS model transitions can silently change dynamic relocations, GOT/TLS descriptor layout, or call sequences, so both static and dynamic output checks matter.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 14 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
