# Research: sources/llvm-project/lld/test/COFF/wrap-dllimport.s

## Purpose
`sources/llvm-project/lld/test/COFF/wrap-dllimport.s` is a COFF lit regression test for wrap, weak behavior on coff, i386. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. Check that we can wrap a dllimported symbol, so that references to __imp_<symbol> gets redirected to a symbol that already exists or a defined local import instead.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include `_entry`, `___wrap_foo`, `__imp____wrap_bar`, `___wrap_bar`, `_foo`, `_bar`; notable directives/attributes include `.global _entry`, `.global ___wrap_foo`, `.weak __imp____wrap_bar`, `.global ___wrap_bar`, `.global _foo`, `.global _bar`; relocations named in the file include none visible in this file. The file has 60 source lines and exercises themes: wrap, weak.

## Control Flow
 The main lit flow is: 1. `split-file %s %t.dir` 2. `llvm-mc -filetype=obj -triple=i686-win32-gnu %t.dir/main.s -o %t.main.obj` 3. `llvm-mc -filetype=obj -triple=i686-win32-gnu %t.dir/other.s -o %t.other.obj` 4. `lld-link -dll -out:%t.dll %t.other.obj -noentry -safeseh:no -export:foo -export:bar -implib:%t.lib` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `split-file`, `llvm-mc`, `lld-link`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: x86; target assumptions: coff, i386; FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
`--wrap` tests are sensitive to exact `__wrap_` and `__real_` naming and archive extraction order.

## Test/Build Signals
Test/build evidence is carried by 6 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`. The visible tools are `split-file`, `llvm-mc`, `lld-link`, `llvm-objdump`, `FileCheck`.
