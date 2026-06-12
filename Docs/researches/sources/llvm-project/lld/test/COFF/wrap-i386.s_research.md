# Research: sources/llvm-project/lld/test/COFF/wrap-i386.s

## Purpose
`sources/llvm-project/lld/test/COFF/wrap-i386.s` is a COFF lit regression test for wrap behavior on i386, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-NEXT: movl $0x11010, %edx CHECK-NEXT: movl $0x11000, %edx _foo = 0x00011000 = 69632

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include `_entry`, `_foo`, `___wrap_foo`, `___real_foo`; notable directives/attributes include `.global _entry`, `.global _foo`, `.global ___wrap_foo`, `.global ___real_foo`; relocations named in the file include none visible in this file. The file has 49 source lines and exercises themes: wrap.

## Control Flow
 The main lit flow is: 1. `split-file %s %t.dir` 2. `llvm-mc -filetype=obj -triple=i686-win32-gnu %t.dir/main.s -o %t.main.obj` 3. `llvm-mc -filetype=obj -triple=i686-win32-gnu %t.dir/other.s -o %t.other.obj` 4. `lld-link -out:%t.exe %t.main.obj %t.other.obj -entry:entry -subsystem:console -debug:symtab -safeseh:no -wrap:foo -wrap:nosuchsym` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `split-file`, `llvm-mc`, `lld-link`, `llvm-objdump`, `FileCheck`, `llvm-readobj`; lit gating: REQUIRES: x86; target assumptions: i386, coff; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
`--wrap` tests are sensitive to exact `__wrap_` and `__real_` naming and archive extraction order.

## Test/Build Signals
Test/build evidence is carried by 9 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `split-file`, `llvm-mc`, `lld-link`, `llvm-objdump`, `FileCheck`, `llvm-readobj`.
