# Research: sources/llvm-project/lld/test/ELF/loongarch-call36.s

## Purpose
Exercises LoongArch ELF relocation handling in ld.lld for the instruction or relocation family named by the test file.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `loongarch64-unknown-elf`.
- Relocation/data interfaces under test: `R_LARCH_CALL36`.
- Section constructs include `.text=0x20010 --section-start=.sec.foo=0x60020 -o %t/exe1`, `.text=0x20010 --section-start=.sec.foo=0x40020 -o %t/exe2`, `.text:`, `.text=0x20000 --section-start=.sec.foo=0x2000020000 -o /dev/null 2>&1 | \`, `.text+0x0): relocation R_LARCH_CALL36 out of range: 137438953472 is not in [-137439084544, 137438822399]; references 'foo'`, `.text=0x20000 --section-start=.sec.foo=0x40001 -o /dev/null 2>&1 | \`, `.text+0x0): improper alignment for relocation R_LARCH_CALL36: 0x20001 is not aligned to 4 bytes`, `.text  0x1274670: { *(.text) }`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t; llvm-mc --filetype=obj --triple=loongarch64-unknown-elf %t/a.s -o %t/a.o; ld.lld %t/a.o --section-start=.text=0x20010 --section-start=.sec.foo=0x60020 -o %t/exe1`. The file contains 13 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `loongarch`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`.

## Integration points
- Integrates with the LoongArch target backend in LLD, especially relocation evaluation, PLT/GOT/TLS handling, and relaxation passes.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LoongArch encodings are sensitive to immediate range, alignment, paired relocation semantics, and relaxation side effects; small backend changes can alter exact disassembly or relocation dumps.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 13 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
