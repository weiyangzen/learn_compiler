# Research: sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-thunk.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-thunk.s` is a ELF lit regression test for got, pac, cortex-a53-843419 behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / %t2 is 128 Megabytes, so delete it early. / Test cases for Cortex-A53 Erratum 843419 that involve interactions with / range extension thunks. Both erratum fixes and range extension thunks need

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text.01, "ax", %progbits`, `.text.02, "ax", %progbits`, `.text.03, "ax", %progbits`, `.text.04, "ax", %progbits`, `.data`; exported or referenced symbols include `_start`, `t3_ff8_ldr`, `far_away`, `dat`; notable directives/attributes include `.globl _start`, `.type _start, %function`, `.globl t3_ff8_ldr`, `.type t3_ff8_ldr, %function`, `.globl far_away`, `.type far_away, function`, `.globl dat`; relocations named in the file include none visible in this file. The file has 57 source lines and exercises themes: got, pac, cortex-a53-843419.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 2. `echo "SECTIONS { \` 3. `.text1 0x10000 : { *(.text.01) *(.text.02) *(.text.03) } \` 4. `.text2 0x10010000 : { *(.text.04) } } " > %t.script` Instruction/control-transfer cues visible in the source include `far_away`, `x0`, `x1`, `0x11008`, `0x11004`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `echo`, `ld.lld`, `FileCheck`, `llvm-objdump`, `rm`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK-PRINT`, `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
erratum-fix tests depend on exact instruction alignment and synthetic thunk placement; processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 8 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK-PRINT`, `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `echo`, `ld.lld`, `FileCheck`, `llvm-objdump`, `rm`.
