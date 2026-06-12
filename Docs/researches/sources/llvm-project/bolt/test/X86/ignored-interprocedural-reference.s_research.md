# Research: sources/llvm-project/bolt/test/X86/ignored-interprocedural-reference.s

## Purpose
Checks perf2bolt handling of interprocedural references from an ignored function region.

## Important APIs/Data Structures
The file defines `main`, `main.cold`, `foo`, and `foo_secondary`, with BOLT initially restricted to `--funcs=main` and BAT enabled.

Source-level symbols observed: `main`, `main.cold`, `foo`, `foo_secondary`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
After generating pre-aggregated data on the BOLT output, `perf2bolt` must emit fdata and YAML calls for `main` to `foo` with the expected discriminator.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates BAT address translation, ignored-function handling, pre-aggregated profile conversion, and YAML call-site output.

## Risks
The risk is dropping or misattributing calls that cross from processed to ignored/interprocedural regions.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -nostdlib -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.out --enable-bat -funcs=main`
- `RUN: link_fdata %s %t.out %t.preagg PREAGG`
- `RUN: perf2bolt %t.out -p %t.preagg --pa -o %t.fdata -w %t.yaml`
- `RUN: FileCheck %s --input-file=%t.fdata --check-prefix=CHECK-FDATA`
- `RUN: FileCheck %s --input-file=%t.yaml --check-prefix=CHECK-YAML`

Representative check anchors:
- `CHECK-FDATA: 1 main 0 1 foo a 1 1`
- `CHECK-YAML: name: main`
- `CHECK-YAML: calls: {{.*}} disc: 1`

