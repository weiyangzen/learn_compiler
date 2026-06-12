# Research: sources/llvm-project/bolt/test/X86/instrument-no-fini.s

## Purpose
Checks instrumentation behavior for a PIE binary with `DT_INIT` but no `DT_FINI` or `DT_FINI_ARRAY`.

## Important APIs/Data Structures
The source defines `_start`, forces relocation mode, and defines `_init`; it intentionally has no fini hook sections.

Source-level symbols observed: `_start`, `_init`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
Default instrumentation must fail with a diagnostic requiring fini support; adding `--instrumentation-sleep-time=1` allows BOLT to pass and hook runtime initialization via `DT_INIT`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux,bolt-runtime,target=x86_64-{{.*}}`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates BOLT instrumentation runtime lifecycle checks, ELF dynamic tags, and init hook selection.

## Risks
Without a fini path, instrumentation data finalization can be unsafe unless the sleep-time mode changes runtime expectations.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -triple x86_64 -filetype=obj %s -o %t.o`
- `RUN: ld.lld -q -pie -o %t.exe %t.o`
- `RUN: llvm-readelf -d %t.exe | FileCheck --check-prefix=CHECK-NO-FINI %s`
- `RUN: not llvm-bolt --instrument -o %t.out %t.exe 2>&1 | FileCheck %s --check-prefix=CHECK-BOLT-FAIL`
- `RUN: llvm-bolt --instrument --instrumentation-sleep-time=1 -o %t.out %t.exe 2>&1 | FileCheck %s --check-prefix=CHECK-BOLT-PASS`

Representative check anchors:
- `CHECK-NO-FINI: INIT`
- `CHECK-NO-FINI-NOT: FINI`
- `CHECK-NO-FINI-NOT: FINI_ARRAY`
- `CHECK-BOLT-FAIL: Instrumentation needs either DT_FINI or DT_FINI_ARRAY`
- `CHECK-BOLT-PASS-NOT: Instrumentation needs either DT_FINI or DT_FINI_ARRAY`
- `CHECK-BOLT-PASS: runtime library initialization was hooked via DT_INIT`

