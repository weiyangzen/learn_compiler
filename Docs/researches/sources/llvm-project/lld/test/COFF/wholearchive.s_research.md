# Research: sources/llvm-project/lld/test/COFF/wholearchive.s

## Purpose
`sources/llvm-project/lld/test/COFF/wholearchive.s` is a COFF lit regression test for archive, wholearchive behavior on x86_64, windows-msvc, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. PR43744: Test no inputs except a whole archive. CHECK-IMPLIB: Symbol: __imp_exportfn3 CHECK-IMPLIB: Symbol: exportfn3

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `main`; notable directives/attributes include `.global main`; relocations named in the file include none visible in this file. The file has 32 source lines and exercises themes: archive, wholearchive.

## Control Flow
 The main lit flow is: 1. `yaml2obj %p/Inputs/export.yaml -o %t.archive.obj` 2. `rm -f %t.archive.lib` 3. `llvm-ar rcs %t.archive.lib %t.archive.obj` 4. `llvm-mc -triple=x86_64-windows-msvc %s -filetype=obj -o %t.main.obj` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `yaml2obj`, `rm`, `llvm-ar`, `llvm-mc`, `lld-link`, `llvm-readobj`, `FileCheck`, `mkdir`; lit gating: REQUIRES: x86; target assumptions: x86_64, windows-msvc, coff, x86_64 Windows COFF; FileCheck prefixes: `CHECK-IMPLIB`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 12 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK-IMPLIB`. The visible tools are `yaml2obj`, `rm`, `llvm-ar`, `llvm-mc`, `lld-link`, `llvm-readobj`, `FileCheck`, `mkdir`.
