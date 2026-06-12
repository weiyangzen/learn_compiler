# Research: sources/llvm-project/lld/test/COFF/undefined-symbol.s

## Purpose
`sources/llvm-project/lld/test/COFF/undefined-symbol.s` is a COFF lit regression test for undefined behavior on x86_64, windows-msvc, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. NODEMANGLE: error: undefined symbol: ?foo@@YAHXZ NODEMANGLE: error: undefined symbol: ?bar@@YAHXZ NODEMANGLE: error: undefined symbol: __imp_?baz@@YAHXZ

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text,"xr",one_only,main`, `.text,"xr",one_only,f2`; exported or referenced symbols include `main`, `f1`, `f2`; notable directives/attributes include `.globl main`, `.globl f2`; relocations named in the file include none visible in this file. The file has 41 source lines and exercises themes: undefined.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=x86_64-windows-msvc -filetype=obj -o %t.obj %s` 2. `not lld-link /out:%t.exe %t.obj 2>&1 | FileCheck %s` 3. `not lld-link /out:%t.exe /demangle %t.obj 2>&1 | FileCheck %s` 4. `not lld-link /out:%t.exe /demangle:no %t.obj 2>&1 | FileCheck --check-prefix=NODEMANGLE %s` Instruction/control-transfer cues visible in the source include `"?foo@@YAHXZ"`, `"?bar@@YAHXZ"`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`, `FileCheck`, `not`; lit gating: REQUIRES: x86; target assumptions: x86_64, windows-msvc, coff, x86_64 Windows COFF; FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
diagnostic wording and symbol spelling are intentionally observable, so small message changes can break checks.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`. The visible tools are `llvm-mc`, `lld-link`, `FileCheck`, `not`.
