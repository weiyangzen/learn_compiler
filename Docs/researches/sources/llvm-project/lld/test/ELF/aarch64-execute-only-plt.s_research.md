# Research: sources/llvm-project/lld/test/ELF/aarch64-execute-only-plt.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-execute-only-plt.s` is a ELF lit regression test for plt, ifunc, execute-only behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-LABEL: Section Headers: CHECK-LABEL: Program Headers: CHECK-NEXT: LOAD

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text,"axy",@progbits,unique,0`; exported or referenced symbols include `bar`, `_start`, `foo`; notable directives/attributes include `.global bar`, `.global _start`, `.globl foo`, `.type foo STT_GNU_IFUNC`; relocations named in the file include none visible in this file. The file has 35 source lines and exercises themes: plt, ifunc, execute-only.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %s -o %t.o` 2. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %S/Inputs/plt-aarch64.s -o %t2.o` 3. `ld.lld -shared %t2.o -soname=t2.so -o %t2.so` 4. `ld.lld %t.o %t2.so -o %t` Instruction/control-transfer cues visible in the source include `foo`, `bar`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 5 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`.
