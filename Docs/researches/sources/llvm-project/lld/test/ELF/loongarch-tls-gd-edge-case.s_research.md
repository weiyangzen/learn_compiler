# Research: sources/llvm-project/lld/test/ELF/loongarch-tls-gd-edge-case.s

## Purpose
Exercises LoongArch TLS relocation handling in ld.lld, covering code sequences and dynamic/static relocation forms for this TLS model.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_32`, `R_LARCH_TLS_DTPMOD32`, `R_LARCH_TLS_DTPREL32`, `R_LARCH_TLS_TPREL32`, `R_LARCH_64`, `R_LARCH_TLS_DTPMOD64`, `R_LARCH_TLS_DTPREL64`, `R_LARCH_TLS_TPREL64`, `R_LARCH_TLS_TPRELnn`, `R_LARCH_TLS_DTPMODnn`.
- Section constructs include `.section .tbss,"awT",@nobits`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-mc --filetype=obj --triple=loongarch32 --mattr=-32s %s -o %t.la32.o; ld.lld %t.la32.o -shared -o %t.la32; llvm-mc --filetype=obj --triple=loongarch64 %s -o %t.la64.o`. The file contains 8 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.
- TLS model transitions can silently change dynamic relocations, GOT/TLS descriptor layout, or call sequences, so both static and dynamic output checks matter.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 8 directive(s).
- Disassembly checks verify exact machine-code relaxation or relocation results.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
