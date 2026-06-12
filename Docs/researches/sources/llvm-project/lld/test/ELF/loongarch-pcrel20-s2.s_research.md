# Research: sources/llvm-project/lld/test/ELF/loongarch-pcrel20-s2.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Target triples/features: `loongarch32-unknown-elf`, `loongarch64-unknown-elf`.
- Relocation/data interfaces under test: `R_LARCH_PCREL20_S2`.
- Section constructs include `.text=0x20000 --section-start=.data=0x20008 -o %t.la32.1`, `.text=0x20000 --section-start=.data=0x20008 -o %t.la64.1`, `.text=0x20000 --section-start=.data=0x220000 -o /dev/null 2>&1 | \`, `.text+0x0): relocation R_LARCH_PCREL20_S2 out of range: 2097152 is not in [-2097152, 2097151]; references section '.data'`, `.text=0x20000 --section-start=.data=0x40001 -o /dev/null 2>&1 | \`, `.text+0x0): improper alignment for relocation R_LARCH_PCREL20_S2: 0x20001 is not aligned to 4 bytes`, `.data`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-mc --filetype=obj --triple=loongarch32-unknown-elf %s -o %t.la32.o; llvm-mc --filetype=obj --triple=loongarch64-unknown-elf %s -o %t.la64.o; ld.lld %t.la32.o --section-start=.text=0x20000 --section-start=.data=0x20008 -o %t.la32.1`. The file contains 14 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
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
- Build/test signal is the lit `RUN:` pipeline with 14 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`.
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
