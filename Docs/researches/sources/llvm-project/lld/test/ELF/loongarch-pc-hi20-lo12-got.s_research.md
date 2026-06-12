# Research: sources/llvm-project/lld/test/ELF/loongarch-pc-hi20-lo12-got.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `opt`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `loongarch64`, `loongarch32`.
- Section constructs include `.rodata and .text are sufficiently close to`, `.rodata 0x1800: { *(.rodata) }`, `.text   0x2800: { *(.text) }`, `.rodata and .text are sufficiently far apart`, `.rodata 0x800-4: { *(.rodata) }`, `.text   0x80001000: { *(.text) }  /* (0x800-4)+2GB+0x800+4 */`, `.text   0x1000: { *(.text) }`, `.rodata 0x80000800 : { *(.rodata) }  /* 0x1000+2GB-0x800 */`.
- Notable linkage/visibility attributes: `hidden`, `global`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-mc --filetype=obj --triple=loongarch64 a.s -o a.o; llvm-mc --filetype=obj --triple=loongarch64 unpaired.s -o unpaired.o`. The file contains 17 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`, `opt`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 17 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK32`, `CHECK32-NEXT`.
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
