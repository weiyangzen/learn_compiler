# Research: sources/llvm-project/lld/test/ELF/aarch64-execute-only.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-execute-only.s` is a ELF lit regression test for execute-only behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. ERR-NOROSEGMENT: error: --execute-only and --no-rosegment cannot be used together CHECK-NEXT: LOAD 0x000248 0x0000000000010248 0x0000000000010248 0x{{.*}} 0x{{.*}} R E 0x10000 CHECK-NEXT: LOAD 0x00024c 0x000000000002024c 0x000000000002024c 0x{{.*}} 0x{{.*}} E 0x10000

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.foo,"axy"`; exported or referenced symbols include none visible in this file; notable directives/attributes include none visible in this file; relocations named in the file include none visible in this file. The file has 35 source lines and exercises themes: execute-only.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 2. `ld.lld --xosegment %t.o -o %t.so -shared` 3. `llvm-readelf -l %t.so | FileCheck --implicit-check-not=LOAD %s` 4. `not ld.lld --execute-only --no-rosegment %t.o -shared -o /dev/null 2>&1 | FileCheck --check-prefix=ERR-NOROSEGMENT %s` Instruction/control-transfer cues visible in the source include `"`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 8 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
