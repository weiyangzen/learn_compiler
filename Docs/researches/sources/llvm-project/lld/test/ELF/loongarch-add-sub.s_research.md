# Research: sources/llvm-project/lld/test/ELF/loongarch-add-sub.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Target triples/features: `loongarch64-unknown-elf`.
- Relocation/data interfaces under test: `R_LARCH_ADD64`, `R_LARCH_SUB64`, `R_LARCH_ADD32`, `R_LARCH_SUB32`, `R_LARCH_ADD16`, `R_LARCH_SUB16`, `R_LARCH_ADD8`, `R_LARCH_SUB8`, `R_LARCH_ADD6`, `R_LARCH_SUB6`.
- Section constructs include `.text=0x1234567890 --section-start=.rodata=0x9876543210 %t.la64.o -o %t.la64`, `.rodata %t.la64 | FileCheck --check-prefix=CHECK %s`, `.rodata':`, `.text`, `.rodata`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-mc --filetype=obj --triple=loongarch64-unknown-elf %s -o %t.la64.o; ld.lld --section-start=.text=0x1234567890 --section-start=.rodata=0x9876543210 %t.la64.o -o %t.la64; llvm-readelf -x .rodata %t.la64 | FileCheck --check-prefix=CHECK %s`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 3 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
