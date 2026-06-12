# Research: sources/llvm-project/lld/test/COFF/wrap-with-archive.s

## Purpose
`sources/llvm-project/lld/test/COFF/wrap-with-archive.s` is a COFF lit regression test for wrap, archive behavior on x86_64, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. Note: No real definition of foo exists here, but that works fine as long as there's no actual references to __real_foo.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include `entry`, `__wrap_foo`, `other_func`; notable directives/attributes include `.global entry`, `.global __wrap_foo`, `.global other_func`; relocations named in the file include none visible in this file. The file has 30 source lines and exercises themes: wrap, archive.

## Control Flow
 The main lit flow is: 1. `split-file %s %t.dir` 2. `llvm-mc -filetype=obj -triple=x86_64-win32-gnu %t.dir/main.s -o %t.main.obj` 3. `llvm-mc -filetype=obj -triple=x86_64-win32-gnu %t.dir/wrap.s -o %t.wrap.obj` 4. `llvm-mc -filetype=obj -triple=x86_64-win32-gnu %t.dir/other.s -o %t.other.obj` Instruction/control-transfer cues visible in the source include `foo`, `other_func`.

## Dependencies
toolchain commands visible in the file: `split-file`, `llvm-mc`, `rm`, `llvm-ar`, `mkdir`, `lld-link`; lit gating: REQUIRES: x86; target assumptions: x86_64, coff.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
`--wrap` tests are sensitive to exact `__wrap_` and `__real_` naming and archive extraction order.

## Test/Build Signals
Test/build evidence is carried by 8 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes none visible in this file. The visible tools are `split-file`, `llvm-mc`, `rm`, `llvm-ar`, `mkdir`, `lld-link`.
