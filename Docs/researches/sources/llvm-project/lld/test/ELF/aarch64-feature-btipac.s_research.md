# Research: sources/llvm-project/lld/test/ELF/aarch64-feature-btipac.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-feature-btipac.s` is a ELF lit regression test for plt, bti, pac behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. # Build shared library with all inputs having BTI and PAC, expect PLT # entries supporting both PAC and BTI. For a shared library this means: # PLT[0] has bti c at start

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `".note.gnu.property", "a"`, `.text`; exported or referenced symbols include `_start`, `func1`, `func3`; notable directives/attributes include `.globl _start`, `.type func1,%function`, `.globl func3`, `.type func3,%function`, `.note.gnu.property`, `.section ".note.gnu.property"`; relocations named in the file include none visible in this file. The file has 174 source lines and exercises themes: plt, bti, pac.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %s -o %t.o` 2. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %p/Inputs/aarch64-btipac1.s -o %t1.o` 3. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %p/Inputs/aarch64-func3.s -o %t3.o` 4. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %p/Inputs/aarch64-func3-btipac.s -o %t3btipac.o` Instruction/control-transfer cues visible in the source include `x17`, `0x10380`, `x16`, `0x2103a0`, `0x210310`, `func2`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 12 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`.
