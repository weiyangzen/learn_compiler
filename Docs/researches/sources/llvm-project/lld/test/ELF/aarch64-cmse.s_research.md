# Research: sources/llvm-project/lld/test/ELF/aarch64-cmse.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-cmse.s` is a ELF lit regression test for cmse behavior on aarch64, arm, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. ERR_CMSE_IMPLIB: error: --cmse-implib is only supported on ARM targets ERR_IN_IMPLIB: error: --in-implib is only supported on ARM targets ERR_OUT_IMPLIB: error: --out-implib is only supported on ARM targets

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include `FileHeader`, `Class`, `Data`, `Type`, `Machine`; notable directives/attributes include none visible in this file; relocations named in the file include none visible in this file. The file has 16 source lines and exercises themes: cmse.

## Control Flow
 The main lit flow is: 1. `yaml2obj %s -o %t.o` 2. `not ld.lld --cmse-implib %t.o -o /dev/null 2>&1 | FileCheck %s --check-prefix=ERR_CMSE_IMPLIB` 3. `not ld.lld --in-implib=%t.o %t.o -o /dev/null 2>&1 | FileCheck %s --check-prefix=ERR_IN_IMPLIB` 4. `not ld.lld --out-implib=out.lib %t.o -o /dev/null 2>&1 | FileCheck %s --check-prefix=ERR_OUT_IMPLIB` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `yaml2obj`, `ld.lld`, `FileCheck`, `not`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, arm, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `yaml2obj`, `ld.lld`, `FileCheck`, `not`.
