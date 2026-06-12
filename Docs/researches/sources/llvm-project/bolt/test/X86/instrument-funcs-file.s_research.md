# Research: sources/llvm-project/bolt/test/X86/instrument-funcs-file.s

## Purpose
Tests `--instrument-funcs-file` filtering for BOLT instrumentation.

## Important APIs/Data Structures
The binary defines `_start`, `foo`, `bar`, `baz`, `_init`, and `_fini`; the lit script creates a function list containing `foo` and `bar`, an empty file, and a missing file.

Source-level symbols observed: `_start`, `foo`, `bar`, `baz`, `_init`, `_fini`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT instrumentation should report two descriptors for explicit filtering, one descriptor when hot-only profile filtering intersects the list, zero for an empty list, and an open error for the missing file.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux,bolt-runtime,target=x86_64-{{.*}}`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates instrumentation selection, file parsing, hot-only filtering with fdata, runtime init/fini hooks, and error reporting.

## Risks
The risk is instrumenting too many or too few functions, especially when list filtering and hot-only filtering are combined.

## Test/Build Signals
Primary RUN directives:
- `RUN: %clang %cflags %s -o %t.exe -Wl,-q`
- `RUN: link_fdata %s %t.exe %t.fdata`
- `RUN: echo "foo" > %t.funcs`
- `RUN: echo "bar" >> %t.funcs`
- `RUN: llvm-bolt --instrument --instrument-funcs-file=%t.funcs \`
- `RUN:     -o %t.a.out %t.exe 2>&1 | FileCheck %s --check-prefix=CHECK-A`
- `RUN: llvm-bolt --instrument --instrument-funcs-file=%t.funcs \`
- `RUN:     --instrument-hot-only --data %t.fdata \`

Representative check anchors:
- `CHECK-A: BOLT-INSTRUMENTER: Number of function descriptors: 2`
- `CHECK-B: BOLT-INSTRUMENTER: Number of function descriptors: 1`
- `CHECK-C: BOLT-INSTRUMENTER: Number of function descriptors: 0`
- `CHECK-D: instrument-funcs-file {{.*}}.missing{{.*}} can't be opened`

