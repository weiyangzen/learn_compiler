# Research: sources/llvm-project/bolt/test/X86/fix-branches-broken-cfg.s

## Purpose
Ensures `fixBranches()` is not applied after validation has marked a function CFG broken because of internal calls.

## Important APIs/Data Structures
The file defines `foo` and `main`; `main` calls an internal label `.L1`, then has normal function body code and fdata on a call to `foo`.

Source-level symbols observed: `foo`, `main`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT runs splitting and ext-tsp block reordering with profile data; the expected signal is an `internal call detected` diagnostic rather than assertions or unsafe branch fixing.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates internal-call validation, CFG simplicity flags, function splitting, and branch relaxation/fixing.

## Risks
Running branch fixing on an invalid CFG can change control flow based on false successor assumptions or trip assertions.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc --filetype=obj --triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: link_fdata %s %t.o %t.fdata`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt --split-functions --split-strategy=cdsplit \`
- `RUN:         --data=%t.fdata --reorder-blocks=ext-tsp 2>&1 | FileCheck %s`

Representative check anchors:
- `CHECK: internal call detected`

