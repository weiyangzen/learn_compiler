# Research: sources/llvm-project/compiler-rt/test/cfi/cross-dso/icall/dlopen.cpp

This report is based only on `sources/llvm-project/compiler-rt/test/cfi/cross-dso/icall/dlopen.cpp`. The file has 156 line(s) and about 4605 byte(s).

## Purpose
Tests cross-DSO CFI registration across dlopen/dlclose, code-page mutation, and mixed instrumented libraries.

## Important APIs/Data Structures
Important APIs/data structures include classes or structs `A`, `B`, functions `B::f`, `do_nothing`, `A::f`, `save_code`, `restore_code`, `main`, and includes `<assert.h>`, `<dlfcn.h>`, `<stdio.h>`, `<stdint.h>`, `<string.h>`, `<sys/mman.h>`, `<string>`, `"../../utils.h"`.

## Control Flow
The lit RUN lines compile the same source under CFI, diagnostic CFI, plain clang, or cross-DSO variants. Runtime code then constructs deliberately valid or invalid objects/function pointers, triggers a call/cast/delete path, and FileCheck or exit status verifies whether CFI traps, reports, or permits execution.

## Dependencies
Depends on CFI lit substitutions such as `%clangxx_cfi`, `%clang_cfi`, `%clangxx_cfi_diag`, `%clangxx_cfi_dso`, `%expect_crash`, `%run`, `FileCheck`, and often `utils.h`, C++ ABI support, shared-library loading, or sanitizer stats tooling.

## Integration Points
Integration point is compiler-rt CFI end-to-end testing: this file links frontend instrumentation, LTO/type metadata, runtime CFI checks, sanitizer diagnostics, and platform feature gating into one executable scenario.

## Risks
Risks include target ABI differences in vtable layout, optimizer/devirtualization changing where checks are emitted, diagnostic text drift, shared-library loader behavior, and tests that intentionally execute undefined behavior to reach the sanitizer check.

## Test/Build Signals
lit executes 30 RUN directive(s), primarily `%clangxx_cfi_dso -DSHARED_LIB %s -fPIC -shared -o %t1-so.so`; gating directives: `// REQUIRES: cxxabi`; success is mostly encoded as process exit status or assertions rather than CHECK output.
