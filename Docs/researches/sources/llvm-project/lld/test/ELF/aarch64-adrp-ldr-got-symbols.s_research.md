# Research: sources/llvm-project/lld/test/ELF/aarch64-adrp-ldr-got-symbols.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-adrp-ldr-got-symbols.s` is a ELF lit regression test for undefined, got, ifunc behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. # This test verifies that the pair adrp + ldr is relaxed/not relaxed # depending on the target symbol properties. # Symbol 'hidden_sym' is nonpreemptible, the relaxation should be applied.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text 0x300100: { *(.text) }`, `.text`; exported or referenced symbols include `LIB`, `LIB-NEXT`, `EXE`, `EXE-NEXT`, `abs_sym`, `hidden_sym`, `global_sym`, `ifunc_sym`, `_start`; notable directives/attributes include `.global abs_sym`, `.hidden abs_sym`, `.hidden hidden_sym`, `.global global_sym`, `.type ifunc_sym STT_GNU_IFUNC`, `.hidden ifunc_sym`, `.global _start`; relocations named in the file include none visible in this file. The file has 88 source lines and exercises themes: undefined, got, ifunc.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t` 2. `llvm-mc -filetype=obj -triple=aarch64 %t/symbols.s -o %t/symbols.o` 3. `llvm-mc -filetype=obj -triple=aarch64 %t/abs.s -o %t/abs.o` 4. `ld.lld -shared -T %t/linker.t %t/symbols.o %t/abs.o -o %t/symbols.so` Instruction/control-transfer cues visible in the source include `+`, `is`, `x0`, `x1`, `x2`, `x3`, `x4`, `pair`.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
diagnostic wording and symbol spelling are intentionally observable, so small message changes can break checks.

## Test/Build Signals
Test/build evidence is carried by 9 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
