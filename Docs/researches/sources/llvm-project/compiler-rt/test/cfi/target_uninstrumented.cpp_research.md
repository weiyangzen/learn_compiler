# Research: sources/llvm-project/compiler-rt/test/cfi/target_uninstrumented.cpp

This report is based only on `sources/llvm-project/compiler-rt/test/cfi/target_uninstrumented.cpp`. The file has 48 line(s) and about 1142 byte(s).

## Purpose
Tests diagnostics when a CFI-instrumented executable receives an object from an uninstrumented shared library.

## Important APIs/Data Structures
Important APIs/data structures include classes or structs `A`, `B`, functions `B::f`, `A::f`, `main`, and includes `<stdio.h>`, `<string.h>`.

## Control Flow
The lit RUN lines compile the same source under CFI, diagnostic CFI, plain clang, or cross-DSO variants. Runtime code then constructs deliberately valid or invalid objects/function pointers, triggers a call/cast/delete path, and FileCheck or exit status verifies whether CFI traps, reports, or permits execution.

## Dependencies
Depends on CFI lit substitutions such as `%clangxx_cfi`, `%clang_cfi`, `%clangxx_cfi_diag`, `%clangxx_cfi_dso`, `%expect_crash`, `%run`, `FileCheck`, and often `utils.h`, C++ ABI support, shared-library loading, or sanitizer stats tooling.

## Integration Points
Integration point is compiler-rt CFI end-to-end testing: this file links frontend instrumentation, LTO/type metadata, runtime CFI checks, sanitizer diagnostics, and platform feature gating into one executable scenario.

## Risks
Risks include target ABI differences in vtable layout, optimizer/devirtualization changing where checks are emitted, diagnostic text drift, shared-library loader behavior, and tests that intentionally execute undefined behavior to reach the sanitizer check.

## Test/Build Signals
lit executes 4 RUN directive(s), primarily `mkdir -p %t.dir && cd %t.dir`; gating directives: `// REQUIRES: cxxabi`; `// UNSUPPORTED: target={{.*windows-msvc.*}}`; FileCheck or CHECK comments appear 7 time(s), so textual diagnostics are part of the expected signal.
