# Research: sources/llvm-project/compiler-rt/test/cfi/two-vcalls.cpp

This report is based only on `sources/llvm-project/compiler-rt/test/cfi/two-vcalls.cpp`. The file has 60 line(s) and about 1269 byte(s).

## Purpose
Captures an XFAILed optimization expectation that one type check can cover two virtual calls in the same function.

## Important APIs/Data Structures
Important APIs/data structures include classes or structs `Base`, `Derived`, functions `Foo`, `Bar`, `print`, `main`, and includes `<stdio.h>`.

## Control Flow
The lit RUN lines compile the same source under CFI, diagnostic CFI, plain clang, or cross-DSO variants. Runtime code then constructs deliberately valid or invalid objects/function pointers, triggers a call/cast/delete path, and FileCheck or exit status verifies whether CFI traps, reports, or permits execution.

## Dependencies
Depends on CFI lit substitutions such as `%clangxx_cfi`, `%clang_cfi`, `%clangxx_cfi_diag`, `%clangxx_cfi_dso`, `%expect_crash`, `%run`, `FileCheck`, and often `utils.h`, C++ ABI support, shared-library loading, or sanitizer stats tooling.

## Integration Points
Integration point is compiler-rt CFI end-to-end testing: this file links frontend instrumentation, LTO/type metadata, runtime CFI checks, sanitizer diagnostics, and platform feature gating into one executable scenario.

## Risks
Risks include target ABI differences in vtable layout, optimizer/devirtualization changing where checks are emitted, diagnostic text drift, shared-library loader behavior, and tests that intentionally execute undefined behavior to reach the sanitizer check.

## Test/Build Signals
lit executes 2 RUN directive(s), primarily `%clangxx_cfi_diag -o %t %s`; gating directives: `// UNSUPPORTED: target={{.*windows-msvc.*}}`; `// REQUIRES: cxxabi`; `// XFAIL: *`; FileCheck or CHECK comments appear 5 time(s), so textual diagnostics are part of the expected signal.
