# Research: sources/llvm-project/lld/test/COFF/wrap-import.ll

## Purpose
`sources/llvm-project/lld/test/COFF/wrap-import.ll` is a COFF lit regression test for wrap behavior on x86_64, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. Check that wrapping works when the wrapped symbol is imported from a different DLL, redirecting references that used to point at the import thunk, towards the local wrap function instead.

## Important APIs/Data Structures
The important data structures are LLVM IR definitions and module metadata: `func`, `entry`, `__wrap_func`. Directives/triples include `target datalayout = "e-m:w-p270:32:32-p271:32:32-p272:64:64-i64:64-f80:128-n8:16:32:64-S128"`, `target triple = "x86_64-w64-windows-gnu"`, `.global func`. These feed LTO, symbol resolution, COMDAT, weak, or import/export handling depending on the checks in the file. The file has 37 source lines and exercises themes: wrap.

## Control Flow
 The main lit flow is: 1. `split-file %s %t.dir` 2. `llc %t.dir/main.ll -o %t.main.obj --filetype=obj` 3. `llvm-as %t.dir/main.ll -o %t.main.bc` 4. `llvm-mc -filetype=obj -triple=x86_64-win32-gnu %t.dir/lib.s -o %t.lib.obj` Instruction/control-transfer cues visible in the source include `void`.

## Dependencies
toolchain commands visible in the file: `split-file`, `llvm-as`, `llvm-mc`, `lld-link`; lit gating: REQUIRES: x86; target assumptions: x86_64, coff.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
`--wrap` tests are sensitive to exact `__wrap_` and `__real_` naming and archive extraction order.

## Test/Build Signals
Test/build evidence is carried by 7 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes none visible in this file. The visible tools are `split-file`, `llvm-as`, `llvm-mc`, `lld-link`.
