# Research: sources/llvm-project/lld/test/ELF/aarch64-call26-thunk.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-call26-thunk.s` is a ELF lit regression test for aarch64 call26 thunk behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-LABEL: <_start>: CHECK-NEXT: 210120: bl 0x210128 <__AArch64AbsLongThunk_big> CHECK-NEXT: udf #0x0

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `_start`; notable directives/attributes include `.globl _start`; relocations named in the file include none visible in this file. The file has 21 source lines and exercises themes: minimal object/linker fixture behavior.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %S/Inputs/abs.s -o %tabs.o` 2. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 3. `ld.lld %t.o %tabs.o -o %t` 4. `llvm-objdump -d --no-show-raw-insn %t | FileCheck %s` Instruction/control-transfer cues visible in the source include `big`, `0x210128`, `x16`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`. The visible tools are `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
