# Research: sources/llvm-project/lld/test/COFF/undefined-symbol-multi.s

## Purpose
`sources/llvm-project/lld/test/COFF/undefined-symbol-multi.s` is a COFF lit regression test for lto, undefined behavior on x86_64, windows-msvc, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. All references to a single undefined symbol count as a single error -- but at most 10 references are printed. CHECK-NEXT: >>> referenced by {{.*}}tmp.obj:(main)

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text,"xr",one_only,main`; exported or referenced symbols include `main`, `f1`; notable directives/attributes include `.globl main`; relocations named in the file include none visible in this file. The file has 43 source lines and exercises themes: lto, undefined.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=x86_64-windows-msvc -filetype=obj -o %t.obj %s` 2. `echo ".globl bar" > %t.moreref.s` 3. `echo "bar:" >> %t.moreref.s` 4. `echo ' call "?foo@@YAHXZ"' >> %t.moreref.s` Instruction/control-transfer cues visible in the source include `"?foo@@YAHXZ"'`, `"?foo@@YAHXZ"`, `"?bar@@YAHXZ"`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `echo`, `llvm-as`, `lld-link`, `FileCheck`, `not`; lit gating: REQUIRES: x86; target assumptions: x86_64, windows-msvc, coff, x86_64 Windows COFF; FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
diagnostic wording and symbol spelling are intentionally observable, so small message changes can break checks; IR symbol visibility and LTO internalization can change whether the linker sees a definition.

## Test/Build Signals
Test/build evidence is carried by 7 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`. The visible tools are `llvm-mc`, `echo`, `llvm-as`, `lld-link`, `FileCheck`, `not`.
