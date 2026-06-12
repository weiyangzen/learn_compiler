# Research: sources/llvm-project/lld/test/COFF/undefined-symbol-itanium-i386.s

## Purpose
`sources/llvm-project/lld/test/COFF/undefined-symbol-itanium-i386.s` is a COFF lit regression test for undefined behavior on i386, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. NODEMANGLE: error: undefined symbol: __Z3fooi NODEMANGLE: error: undefined symbol: __Z3barPKc NODEMANGLE: error: undefined symbol: __imp___Z3bazv

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text,"xr",one_only,_main`, `.text,"xr",one_only,_f2`; exported or referenced symbols include `_main`, `_f1`, `_f2`; notable directives/attributes include `.globl _main`, `.globl _f2`; relocations named in the file include none visible in this file. The file has 46 source lines and exercises themes: undefined.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=i386-windows-gnu -filetype=obj -o %t.o %s` 2. `not lld-link /lldmingw /out:%t.exe %t.o 2>&1 | FileCheck %s` 3. `not lld-link /lldmingw /out:%t.exe /demangle %t.o 2>&1 | FileCheck %s` 4. `not lld-link /lldmingw /out:%t.exe /demangle:no %t.o 2>&1 | FileCheck --check-prefix=NODEMANGLE %s` Instruction/control-transfer cues visible in the source include `__Z3fooi`, `__Z3barPKc`, `*__imp___Z3bazv`, `_Z3fooi`, `*__imp__cfunc`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`, `FileCheck`, `not`; lit gating: REQUIRES: x86; target assumptions: i386, coff; FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
diagnostic wording and symbol spelling are intentionally observable, so small message changes can break checks.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`. The visible tools are `llvm-mc`, `lld-link`, `FileCheck`, `not`.
