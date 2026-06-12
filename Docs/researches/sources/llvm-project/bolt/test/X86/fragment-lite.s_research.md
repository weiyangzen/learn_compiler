# Research: sources/llvm-project/bolt/test/X86/fragment-lite.s

## Purpose
Validates lite-mode fragment processing when parent functions are profiled and cold siblings should remain tied to them.

## Important APIs/Data Structures
The split-file fixture creates multiple object files with duplicate local `baz` names, hot parents, and matching `.text.cold` fragment symbols, then merges fdata.

Source-level symbols observed: `main`, `foo`, `baz`, `main.cold.1`, `baz.cold.1`.

Relevant sections/directives observed: `.text.cold`.

## Control Flow
BOLT prints CFGs and info messages showing each cold fragment processed as a sibling of a non-ignored function with the correct parent, including disambiguated local names.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates split-file assembly, profile merging, symbol disambiguation, fragment parent selection, and lite-mode filtering.

## Risks
The risky area is assigning a cold fragment to the wrong duplicate parent or dropping it because its own symbol lacks direct hot profile.

## Test/Build Signals
Primary RUN directives:
- `RUN: split-file %s %t`
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %t/main.s -o %t.o`
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %t/baz.s -o %t.baz.o`
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %t/baz2.s -o %t.baz2.o`
- `RUN: link_fdata %s %t.o %t.main.fdata`
- `RUN: link_fdata %s %t.baz.o %t.baz.fdata`
- `RUN: link_fdata %s %t.baz2.o %t.baz2.fdata`
- `RUN: merge-fdata %t.main.fdata %t.baz.fdata %t.baz2.fdata > %t.fdata`

Representative check anchors:
- `CHECK: BOLT-INFO: processing main.cold.1 as a sibling of non-ignored function`
- `CHECK: BOLT-INFO: processing foo.cold.1/1(*2) as a sibling of non-ignored function`
- `CHECK: BOLT-INFO: processing bar.cold.1/1(*2) as a sibling of non-ignored function`
- `CHECK: BOLT-INFO: processing baz.cold.1 as a sibling of non-ignored function`
- `CHECK: BOLT-INFO: processing baz.cold.1/1(*2) as a sibling of non-ignored function`
- `CHECK: BOLT-INFO: processing baz.cold.1/2(*2) as a sibling of non-ignored function`
- `CHECK: Binary Function "main.cold.1" after building cfg`
- `CHECK: Parent : main`

