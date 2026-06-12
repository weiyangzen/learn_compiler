# Research: sources/llvm-project/lld/test/COFF/undefined-symbol-dwarf.s

## Purpose
`sources/llvm-project/lld/test/COFF/undefined-symbol-dwarf.s` is a COFF lit regression test for undefined, version behavior on x86_64, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-NEXT: >>> referenced by /path/to/src{{[/\\]}}undef.cpp:17 CHECK-NEXT: >>> {{.*}}.o:(entry) CHECK-EMPTY:

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`, `.text$_ZN1A5afuncEv,"xr",discard,_ZN1A5afuncEv`, `.debug_abbrev,"dr"`, `.debug_info,"dr"`, `.debug_ranges,"dr"`, `.debug_line,"dr"`; exported or referenced symbols include `entry`, `32;`, `_ZN1A5afuncEv`; notable directives/attributes include `.globl entry # -- Begin function entry`, `.type 32;`, `.globl _ZN1A5afuncEv # -- Begin function _ZN1A5afuncEv`; relocations named in the file include none visible in this file. The file has 100 source lines and exercises themes: undefined, version.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=x86_64-windows-gnu -filetype=obj -o %t.o %s` 2. `not lld-link /lldmingw /out:%t.exe %t.o /entry:entry 2>&1 | FileCheck %s` Instruction/control-transfer cues visible in the source include `_Z3foov`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`, `FileCheck`, `not`; lit gating: REQUIRES: x86; target assumptions: x86_64, coff; FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
diagnostic wording and symbol spelling are intentionally observable, so small message changes can break checks.

## Test/Build Signals
Test/build evidence is carried by 2 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`. The visible tools are `llvm-mc`, `lld-link`, `FileCheck`, `not`.
