# Research: sources/llvm-project/lld/test/ELF/loongarch-relax-tls-le.s

## Purpose
Exercises LoongArch relaxation behavior in ld.lld, checking that relaxable instruction sequences, relocations, and emitted metadata are rewritten or preserved as expected.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Section constructs include `.section .tbss,"awT",@nobits`.

## Control flow
- The lit flow begins with `llvm-mc --filetype=obj --triple=loongarch32 -mattr=+relax --defsym ELF32=1 %s -o %t.32.o; llvm-mc --filetype=obj --triple=loongarch64 -mattr=+relax %s -o %t.64.o; ld.lld %t.32.o -o %t.32`. The file contains 6 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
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

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 6 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
