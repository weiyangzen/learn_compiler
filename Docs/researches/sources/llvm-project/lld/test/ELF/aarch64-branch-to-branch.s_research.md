# Research: sources/llvm-project/lld/test/ELF/aarch64-branch-to-branch.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-branch-to-branch.s` is a ELF lit regression test for relocation, reloc, plt, R_AARCH64_PLT32 behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. # Test that the branch-to-branch optimization follows the links # from f1 -> f2 -> f3 and updates all references to point to f3. # Test that branch-to-branch is disabled by default.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.rodata.vtable,"a"`, `.text._start,"ax"`, `.text.f1,"ax"`, `.text.f2,"ax"`, `.text.f3,"ax"`; exported or referenced symbols include `vtable`, `_start`, `f1`, `f2`, `f3`; notable directives/attributes include `.globl vtable`, `.globl _start`, `.globl f1`, `.globl f2`, `.globl f3`, `.cfi_startproc`, `.cfi_endproc`; relocations named in the file include `R_AARCH64_PLT32`, `R_AARCH64_CALL26`, `R_AARCH64_JUMP26`. The file has 84 source lines and exercises themes: relocation, reloc, plt, R_AARCH64_PLT32, R_AARCH64_CALL26, R_AARCH64_JUMP26.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64-pc-linux %s -o %t.o` 2. `ld.lld %t.o -o %t --branch-to-branch --emit-relocs` 3. `llvm-objdump -d -s %t | FileCheck --check-prefixes=CHECK,B2B %s` 4. `llvm-objdump -r %t | FileCheck --check-prefixes=RELOC,B2B-RELOC %s` Instruction/control-transfer cues visible in the source include `{{.*}}`, `f1`, `f2`, `f3`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 10 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
