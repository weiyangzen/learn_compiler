# Research: sources/llvm-project/compiler-rt/test/cfi/cross-dso/shadow_is_read_only.cpp

This report is based only on `sources/llvm-project/compiler-rt/test/cfi/cross-dso/shadow_is_read_only.cpp`. The file has 88 line(s) and about 2321 byte(s).

## Purpose
Verifies that the cross-DSO CFI shadow mapping is protected against writes after initialization and library transitions.

## Important APIs/Data Structures
Important APIs/data structures include classes or structs `A`, functions `A::f`, `write_shadow`, `main`, and includes `<assert.h>`, `<dlfcn.h>`, `<stdio.h>`, `<stdint.h>`, `<stdlib.h>`, `<string.h>`, `<sys/mman.h>`.

## Control Flow
The lit RUN lines compile the same source under CFI, diagnostic CFI, plain clang, or cross-DSO variants. Runtime code then constructs deliberately valid or invalid objects/function pointers, triggers a call/cast/delete path, and FileCheck or exit status verifies whether CFI traps, reports, or permits execution.

## Dependencies
Depends on CFI lit substitutions such as `%clangxx_cfi`, `%clang_cfi`, `%clangxx_cfi_diag`, `%clangxx_cfi_dso`, `%expect_crash`, `%run`, `FileCheck`, and often `utils.h`, C++ ABI support, shared-library loading, or sanitizer stats tooling.

## Integration Points
Integration point is compiler-rt CFI end-to-end testing: this file links frontend instrumentation, LTO/type metadata, runtime CFI checks, sanitizer diagnostics, and platform feature gating into one executable scenario.

## Risks
Risks include target ABI differences in vtable layout, optimizer/devirtualization changing where checks are emitted, diagnostic text drift, shared-library loader behavior, and tests that intentionally execute undefined behavior to reach the sanitizer check.

## Test/Build Signals
lit executes 9 RUN directive(s), primarily `%clangxx_cfi_dso -std=c++11 -g -DSHARED_LIB %s -fPIC -shared -o %t-cfi-so.so`; gating directives: `// REQUIRES: cxxabi`; `// UNSUPPORTED: android`; FileCheck or CHECK comments appear 2 time(s), so textual diagnostics are part of the expected signal.
