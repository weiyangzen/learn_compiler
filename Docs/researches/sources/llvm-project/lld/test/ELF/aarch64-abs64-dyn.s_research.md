# Research: sources/llvm-project/lld/test/ELF/aarch64-abs64-dyn.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-abs64-dyn.s` is a ELF lit regression test for relocation, reloc, R_AARCH64_ABS64, R_AARCH64_RELATIVE behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. Creates a R_AARCH64_ABS64 relocation against foo and bar CHECK-NEXT: {{.*}} R_AARCH64_RELATIVE - [[BAR_ADDR:.*]] CHECK-NEXT: {{.*}} R_AARCH64_ABS64 foo 0x0

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.data`; exported or referenced symbols include `foo`, `bar`; notable directives/attributes include `.globl foo`, `.global bar`, `.hidden bar`; relocations named in the file include `R_AARCH64_ABS64`, `R_AARCH64_RELATIVE`. The file has 27 source lines and exercises themes: relocation, reloc, R_AARCH64_ABS64, R_AARCH64_RELATIVE.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 2. `ld.lld -shared -o %t.so %t.o` 3. `llvm-readobj --symbols --dyn-relocations %t.so | FileCheck %s` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `cat`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 3 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `cat`.
