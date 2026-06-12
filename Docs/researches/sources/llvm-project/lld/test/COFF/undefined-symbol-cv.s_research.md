# Research: sources/llvm-project/lld/test/COFF/undefined-symbol-cv.s

## Purpose
`sources/llvm-project/lld/test/COFF/undefined-symbol-cv.s` is a COFF lit regression test for undefined behavior on aarch64, x86_64, arm. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-NEXT: >>> referenced by file1.cpp:1 CHECK-NEXT: >>> {{.*}}.obj:(main) CHECK-NEXT: >>> referenced by file1.cpp:2

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text,"xr",one_only,main`, `.text,"xr",one_only,f2`, `.debug$S,"dr",associative,main`, `.debug$S,"dr",associative,f2`, `.debug$S,"dr"`; exported or referenced symbols include `main`, `f1`, `f2`; notable directives/attributes include `.globl main`, `.globl f2`; relocations named in the file include none visible in this file. The file has 115 source lines and exercises themes: undefined.

## Control Flow
 The main lit flow is: 1. `split-file %s %t.dir && cd %t.dir` 2. `llvm-mc -triple=x86_64-windows-msvc -filetype=obj -o test-x86_64.obj test-x86_64.s` 3. `llvm-mc -triple=aarch64-windows-msvc -filetype=obj -o test-aarch64.obj test-aarch64.s` 4. `llvm-mc -triple=arm64ec-windows-msvc -filetype=obj -o test-arm64ec.obj test-aarch64.s` Instruction/control-transfer cues visible in the source include `"?foo@@YAHXZ"`, `"?bar@@YAHXZ"`, `"?baz@@YAHXZ"`.

## Dependencies
toolchain commands visible in the file: `split-file`, `cd`, `llvm-mc`, `rm`, `lld-link`, `FileCheck`, `not`; lit gating: REQUIRES: aarch64, x86; target assumptions: aarch64, x86_64, arm, windows-msvc, coff, x86_64 Windows COFF; FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
diagnostic wording and symbol spelling are intentionally observable, so small message changes can break checks.

## Test/Build Signals
Test/build evidence is carried by 8 `RUN:` command(s), requirements `REQUIRES: aarch64, x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`. The visible tools are `split-file`, `cd`, `llvm-mc`, `rm`, `lld-link`, `FileCheck`, `not`.
