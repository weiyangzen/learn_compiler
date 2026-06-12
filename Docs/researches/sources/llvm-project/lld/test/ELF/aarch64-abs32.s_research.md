# Research: sources/llvm-project/lld/test/ELF/aarch64-abs32.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-abs32.s` is a ELF lit regression test for relocation, reloc, R_AARCH64_ABS32 behavior on aarch64, aarch64_be, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. 220158: S = 0x100, A = 0xfffffeff S + A = 0xffffffff 22015c: S = 0x100, A = -0x80000100

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.data`; exported or referenced symbols include `_start`; notable directives/attributes include `.globl _start`; relocations named in the file include `R_AARCH64_ABS32`. The file has 30 source lines and exercises themes: relocation, reloc, R_AARCH64_ABS32.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && mkdir %t && cd %t` 2. `llvm-mc -filetype=obj -triple=aarch64 %s -o a.o` 3. `llvm-mc -filetype=obj -triple=aarch64_be %s -o a.be.o` 4. `ld.lld a.o --defsym foo=256 -o a` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `rm`, `mkdir`, `cd`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, aarch64_be, elf; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 9 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`. The visible tools are `rm`, `mkdir`, `cd`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
