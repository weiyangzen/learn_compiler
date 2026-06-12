# Research: sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-large2.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-large2.s` is a ELF lit regression test for got, pac, cortex-a53-843419 behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / The temporary files are more than 128MiB. Delete them early. CHECK-NEXT: b 0xc001008 <__CortexA53843419_8001000>

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text.01, "ax", %progbits`, `.text.02, "ax", %progbits`; exported or referenced symbols include `thunk`; notable directives/attributes include none visible in this file; relocations named in the file include none visible in this file. The file has 21 source lines and exercises themes: got, pac, cortex-a53-843419.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 2. `ld.lld --fix-cortex-a53-843419 -Ttext=0x8000000 %t.o -o %t2` 3. `llvm-objdump -d --start-address=0x8001000 --stop-address=0x8001004 %t2 | FileCheck %s` 4. `rm %t.o %t2` Instruction/control-transfer cues visible in the source include `x0`, `x1`, `0xc001008`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
erratum-fix tests depend on exact instruction alignment and synthetic thunk placement; processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`.
