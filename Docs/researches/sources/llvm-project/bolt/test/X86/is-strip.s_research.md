# Research: sources/llvm-project/bolt/test/X86/is-strip.s

## Purpose
Tests BOLT detection and policy for stripped binaries.

## Important APIs/Data Structures
The source itself delegates to `Inputs/linenumber.cpp` for a normal debug-containing executable, then makes a stripped copy with `llvm-strip -s`.

Source-level symbols observed: no exported symbols in this source fixture.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT should accept the unstripped binary, reject the stripped binary by default with `stripped binaries are not supported`, and accept it with `--allow-stripped`.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates symbol/debug availability checks, strip detection, and the `--allow-stripped` override.

## Risks
If stripped detection is wrong, BOLT may attempt unsafe rewriting with insufficient symbol information or reject valid inputs.

## Test/Build Signals
Primary RUN directives:
- `RUN: %clang++ %cflags %p/Inputs/linenumber.cpp -o %t -Wl,-q`
- `RUN: llvm-bolt %t -o %t.out 2>&1 | FileCheck %s -check-prefix=CHECK-NOSTRIP`
- `RUN: cp %t %t.stripped`
- `RUN: llvm-strip -s %t.stripped`
- `RUN: not llvm-bolt %t.stripped -o %t.null 2>&1 | FileCheck %s -check-prefix=CHECK-STRIP`
- `RUN: llvm-bolt %t.stripped -o %t.out --allow-stripped 2>&1 | FileCheck %s -check-prefix=CHECK-NOSTRIP`

Representative check anchors:
- `CHECK-NOSTRIP-NOT: BOLT-ERROR: stripped binaries are not supported.`
- `CHECK-STRIP: BOLT-ERROR: stripped binaries are not supported.`

