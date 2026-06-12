# Research: sources/llvm-project/lld/test/ELF/loongarch-branch.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Target triples/features: `loongarch32`, `loongarch64`.
- Relocation/data interfaces under test: `R_LARCH_B16`, `R_LARCH_B21`, `R_LARCH_B26`.
- Section constructs include `.text+0x0): relocation R_LARCH_B16 out of range: 131072 is not in [-131072, 131071]; references 'foo16'`, `.text+0x4): relocation R_LARCH_B16 out of range: -131076 is not in [-131072, 131071]; references 'bar16'`, `.text+0x8): relocation R_LARCH_B21 out of range: 4194304 is not in [-4194304, 4194303]; references 'foo21'`, `.text+0xc): relocation R_LARCH_B21 out of range: -4194308 is not in [-4194304, 4194303]; references 'bar21'`, `.text+0x10): relocation R_LARCH_B26 out of range: 134217728 is not in [-134217728, 134217727]; references 'foo26'`, `.text+0x14): relocation R_LARCH_B26 out of range: -134217732 is not in [-134217728, 134217727]; references 'bar26'`, `.text+0x0): improper alignment for relocation R_LARCH_B16: 0x1 is not aligned to 4 bytes`, `.text+0x4): improper alignment for relocation R_LARCH_B16: 0x1 is not aligned to 4 bytes`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `rm -rf %t && mkdir %t && cd %t; llvm-mc --filetype=obj --triple=loongarch32 %s -o 32.o; llvm-mc --filetype=obj --triple=loongarch64 %s -o 64.o`. The file contains 15 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 15 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`.
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
