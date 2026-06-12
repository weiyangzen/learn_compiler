# Research: sources/llvm-project/lld/test/ELF/loongarch-relax-pc-hi20-lo12.s

## Purpose
Exercises LoongArch relaxation behavior in ld.lld, checking that relaxable instruction sequences, relocations, and emitted metadata are rewritten or preserved as expected.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Section constructs include `.text=0x10000 --section-start=.data=0x14000 a.32.o -o a.32`, `.text=0x10000 --section-start=.data=0x14000 a.64.o -o a.64`, `.text=0x10000 --section-start=.data=0x14000 a.32.o -shared -o a.32s`, `.text=0x10000 --section-start=.data=0x14000 a.64.o -shared -o a.64s`, `.text=0x10000 --section-start=.data=0x410000 a.32.o -o a.32o`, `.text=0x10000 --section-start=.data=0x410000 a.64.o -o a.64o`, `.text=0x10000 --section-start=.data=0x14000 nonzero.32.o -o nonzero.32`, `.text=0x10000 --section-start=.data=0x14000 nonzero.64.o -o nonzero.64`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-mc --filetype=obj --triple=loongarch32 -mattr=+32s,+relax a.s -o a.32.o; llvm-mc --filetype=obj --triple=loongarch64 -mattr=+relax a.s -o a.64.o`. The file contains 21 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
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
- Build/test signal is the lit `RUN:` pipeline with 21 directive(s).
- Disassembly checks verify exact machine-code relaxation or relocation results.
