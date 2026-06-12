# Research: sources/llvm-project/lld/test/COFF/wx.s

## Purpose
`sources/llvm-project/lld/test/COFF/wx.s` is a COFF lit regression test for wx behavior on x86_64, windows-msvc, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. ERROR: error: ignoring unknown argument '-notarealopt=ion' WARNING: warning: ignoring unknown argument '-notarealopt=ion'

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `main`; notable directives/attributes include `.global main`; relocations named in the file include none visible in this file. The file has 17 source lines and exercises themes: minimal object/linker fixture behavior.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=x86_64-windows-msvc -filetype=obj -o %t.obj %s` 2. `not lld-link /out:%t.exe /entry:main -notarealopt=ion /WX %t.obj 2>&1 | \` 3. `FileCheck -check-prefix=ERROR %s` 4. `not lld-link /out:%t.exe /entry:main -notarealopt=ion /WX:NO /WX %t.obj 2>&1 | \` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`, `opt`, `not`, `FileCheck`; lit gating: REQUIRES: x86; target assumptions: x86_64, windows-msvc, coff, x86_64 Windows COFF.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 6 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes none visible in this file. The visible tools are `llvm-mc`, `lld-link`, `opt`, `not`, `FileCheck`.
