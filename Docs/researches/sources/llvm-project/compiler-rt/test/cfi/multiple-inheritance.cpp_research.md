# Research: sources/llvm-project/compiler-rt/test/cfi/multiple-inheritance.cpp

This report is based only on `sources/llvm-project/compiler-rt/test/cfi/multiple-inheritance.cpp`. The file has 74 line(s) and about 2101 byte(s).

## Purpose
Tests virtual-call CFI for bad casts involving multiple inheritance and base adjustment.

## Important APIs/Data Structures
Important APIs/data structures include classes or structs `A`, `B`, `C`, functions `C::f`, `C::g`, `main`, and includes `<stdio.h>`, `"utils.h"`.

## Control Flow
The lit RUN lines compile the same source under CFI, diagnostic CFI, plain clang, or cross-DSO variants. Runtime code then constructs deliberately valid or invalid objects/function pointers, triggers a call/cast/delete path, and FileCheck or exit status verifies whether CFI traps, reports, or permits execution.

## Dependencies
Depends on CFI lit substitutions such as `%clangxx_cfi`, `%clang_cfi`, `%clangxx_cfi_diag`, `%clangxx_cfi_dso`, `%expect_crash`, `%run`, `FileCheck`, and often `utils.h`, C++ ABI support, shared-library loading, or sanitizer stats tooling.

## Integration Points
Integration point is compiler-rt CFI end-to-end testing: this file links frontend instrumentation, LTO/type metadata, runtime CFI checks, sanitizer diagnostics, and platform feature gating into one executable scenario.

## Risks
Risks include target ABI differences in vtable layout, optimizer/devirtualization changing where checks are emitted, diagnostic text drift, shared-library loader behavior, and tests that intentionally execute undefined behavior to reach the sanitizer check.

## Test/Build Signals
lit executes 18 RUN directive(s), primarily `%clangxx_cfi -o %t1 %s`; gating directives: `// REQUIRES: cxxabi`; success is mostly encoded as process exit status or assertions rather than CHECK output.
