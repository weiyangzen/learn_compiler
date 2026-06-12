# Research: sources/llvm-project/lld/test/ELF/aarch64-copy.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-copy.s` is a ELF lit regression test for copy, relocation, reloc, R_AARCH64_COPY behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-NEXT: Type: SHT_NOBITS CHECK-NEXT: Flags [ CHECK-NEXT: SHF_ALLOC

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `_start`; notable directives/attributes include `.globl _start`; relocations named in the file include `R_AARCH64_COPY`. The file has 76 source lines and exercises themes: copy, relocation, reloc, R_AARCH64_COPY.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64-pc-freebsd %s -o %t.o` 2. `llvm-mc -filetype=obj -triple=aarch64-pc-freebsd %p/Inputs/relocation-copy.s -o %t2.o` 3. `ld.lld -shared %t2.o -soname fixed-length-string.so -o %t2.so` 4. `ld.lld --no-relax %t.o %t2.so -o %t` Instruction/control-transfer cues visible in the source include `x2`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `cat`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 7 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `cat`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
