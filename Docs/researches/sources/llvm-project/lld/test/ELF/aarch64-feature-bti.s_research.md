# Research: sources/llvm-project/lld/test/ELF/aarch64-feature-bti.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-feature-bti.s` is a ELF lit regression test for reloc, got, plt, ifunc behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. # We do not add BTI support when the inputs don't have the .note.gnu.property # field. NOBTIDYN-NOT: 0x0000000070000001 (AARCH64_BTI_PLT)

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `".note.gnu.property", "a"`, `.text`; exported or referenced symbols include `_start`, `func1`; notable directives/attributes include `.globl _start`, `.type func1,%function`, `.note.gnu.property`, `.section ".note.gnu.property"`; relocations named in the file include `R_AARCH64_PLT32`. The file has 297 source lines and exercises themes: reloc, got, plt, ifunc, bti, pac, R_AARCH64_PLT32.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %s -o %t.o` 2. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu --defsym CANONICAL_PLT=1 %s -o %tcanon.o` 3. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu --defsym RELVTABLE_PLT=1 %s -o %trelvtable.o` 4. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %p/Inputs/aarch64-bti1.s -o %t1.o` Instruction/control-transfer cues visible in the source include `BTI`, `0x102f0`, `x16`, `x17`, `0x10380`, `0x210370`, `0x10370`, `0x103b0`, `0x103c8`, `0x210310`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
processor feature notes and landing-pad instructions must stay synchronized; relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 12 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
