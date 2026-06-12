# Research: sources/llvm-project/lld/test/ELF/aarch64-execute-only-report.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-execute-only-report.s` is a ELF lit regression test for execute-only behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. WARNING-NOT: warning: -z execute-only-report: a.o:(.text) does not have SHF_AARCH64_PURECODE flag set WARNING-NOT: warning: -z execute-only-report: a.o:(.text.foo) does not have SHF_AARCH64_PURECODE flag set WARNING: warning: -z execute-only-report: a.o:(.text.bar) does not have SHF_AARCH64_PURECODE flag set

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text,"axy",@progbits,unique,0`, `.text.foo,"axy",@progbits,unique,0`, `.text.bar,"ax",@progbits,unique,0`; exported or referenced symbols include `_start`, `foo`, `bar`; notable directives/attributes include `.globl _start`, `.globl foo`, `.globl bar`; relocations named in the file include none visible in this file. The file has 44 source lines and exercises themes: execute-only.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && mkdir %t && cd %t` 2. `llvm-mc --triple=aarch64 --filetype=obj %s -o a.o` 3. `ld.lld --defsym absolute=0xf0000000 -z execute-only-report=none --fatal-warnings a.o` 4. `ld.lld --defsym absolute=0xf0000000 -z execute-only-report=warning a.o 2>&1 | \` Instruction/control-transfer cues visible in the source include `foo`, `bar`, `absolute`.

## Dependencies
toolchain commands visible in the file: `rm`, `mkdir`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`, `not`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 9 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `rm`, `mkdir`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
