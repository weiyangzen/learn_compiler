# Research: sources/llvm-project/lld/test/ELF/loongarch-pc-aligned.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Section constructs include `.rodata=0x11000 --section-start=.text=0x11ffc -o %t/case1.la32`, `.rodata=0x11000 --section-start=.text=0x11ffc -o %t/case1.la64`, `.rodata=0x11000 --section-start=.text=0x12000 -o %t/case2.la32`, `.rodata=0x11000 --section-start=.text=0x12000 -o %t/case2.la64`, `.rodata=0x117ff --section-start=.text=0x12000 -o %t/case3.la32`, `.rodata=0x117ff --section-start=.text=0x12000 -o %t/case3.la64`, `.rodata=0x11800 --section-start=.text=0x12000 -o %t/case4.la32`, `.rodata=0x11800 --section-start=.text=0x12000 -o %t/case4.la64`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t; llvm-mc --filetype=obj --triple=loongarch32 %t/a.s -o %t/a.la32.o; llvm-mc --filetype=obj --triple=loongarch64 %t/a.s -o %t/a.la64.o`. The file contains 78 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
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
- Build/test signal is the lit `RUN:` pipeline with 78 directive(s).
- Disassembly checks verify exact machine-code relaxation or relocation results.
