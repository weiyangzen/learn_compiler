# Research: sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-large.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-large.s` is a ELF lit regression test for got, pac, cortex-a53-843419 behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. Test case for Cortex-A53 Erratum 843419 in an OutputSection exceeding the maximum branch range. Both range extension thunks and patches are required.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text.01, "ax", %progbits`, `.text.02, "ax", %progbits`, `.text.03, "ax", %progbits`, `.text.04, "ax", %progbits`, `.text.05, "ax", %progbits`, `.text.06, "ax", %progbits`, `.text.07, "ax", %progbits`, `.text.08, "ax", %progbits`, `.text.09, "ax", %progbits`, `.data`; exported or referenced symbols include `_start`, `t3_ff8_ldr`, `t3_ff8_str`, `need_thunk_after_patch`, `t3_ffc_ldr`, `dat`; notable directives/attributes include `.globl _start`, `.type _start, %function`, `.globl t3_ff8_ldr`, `.type t3_ff8_ldr, %function`, `.globl t3_ff8_str`, `.type t3_ff8_str, %function`, `.globl need_thunk_after_patch`, `.type need_thunk_after_patch, %function`, `.globl t3_ffc_ldr`, `.type t3_ffc_ldr, %function`; relocations named in the file include none visible in this file. The file has 115 source lines and exercises themes: got, pac, cortex-a53-843419.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 2. `ld.lld --fix-cortex-a53-843419 -z separate-code %t.o -o %t2` 3. `llvm-objdump --triple=aarch64-linux-gnu -d %t2 --start-address=0x210000 --stop-address=0x21000c | FileCheck --check-prefix=CHECK1 %s` 4. `llvm-objdump --triple=aarch64-linux-gnu -d %t2 --start-address=0x211000 --stop-address=0x211004 | FileCheck --check-prefix=CHECK2 %s` Instruction/control-transfer cues visible in the source include `x16`, `need_thunk_after_patch`, `0x210000`, `x0`, `x1`, `0x6214008`, `0x6214010`, `0x212004`, `0x4214004`, `0x821200c`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK1`, `CHECK1-NEXT`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK3-NEXT`, `CHECK4`, `CHECK4-NEXT`, `CHECK5`, `CHECK5-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
erratum-fix tests depend on exact instruction alignment and synthetic thunk placement; processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 10 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK1`, `CHECK1-NEXT`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK3-NEXT`, `CHECK4`, `CHECK4-NEXT`, `CHECK5`, `CHECK5-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`.
