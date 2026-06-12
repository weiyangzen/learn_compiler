# Research: sources/llvm-project/lld/test/COFF/wrap-real-missing.s

## Purpose
`sources/llvm-project/lld/test/COFF/wrap-real-missing.s` is a COFF lit regression test for wrap, undefined, gc behavior on x86_64, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. Check that we error out properly with an undefined symbol, if __real_foo is referenced and missing, even if the -lldmingw flag is set (which otherwise tolerates certain cases of references to missing

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include `entry`, `__wrap_foo`; notable directives/attributes include `.global entry`, `.global __wrap_foo`; relocations named in the file include none visible in this file. The file has 21 source lines and exercises themes: wrap, undefined, gc.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=x86_64-win32-gnu %s -o %t.obj` 2. `not lld-link -lldmingw -out:%t.exe %t.obj -entry:entry -subsystem:console -wrap:foo 2>&1 | FileCheck %s` Instruction/control-transfer cues visible in the source include `foo`, `__real_foo`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`, `FileCheck`, `not`; lit gating: REQUIRES: x86; target assumptions: x86_64, coff; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
diagnostic wording and symbol spelling are intentionally observable, so small message changes can break checks; `--wrap` tests are sensitive to exact `__wrap_` and `__real_` naming and archive extraction order.

## Test/Build Signals
Test/build evidence is carried by 2 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`. The visible tools are `llvm-mc`, `lld-link`, `FileCheck`, `not`.
