# Research: sources/llvm-project/compiler-rt/test/cfi/cross-dso/util/cfi_stubs.h

This report is based only on `sources/llvm-project/compiler-rt/test/cfi/cross-dso/util/cfi_stubs.h`. The file has 30 line(s) and about 978 byte(s).

## Purpose
This is a hack to access CFI interface that Android has in libdl.so on device, but not in the NDK.

## Important APIs/Data Structures
Important APIs/data structures include classes or structs None visible in this file., functions `init`, `__cfi_slowpath`, `__cfi_slowpath_diag`, and includes `<dlfcn.h>`, `<stdint.h>`, `<stdlib.h>`.

## Control Flow
The lit RUN lines compile the same source under CFI, diagnostic CFI, plain clang, or cross-DSO variants. Runtime code then constructs deliberately valid or invalid objects/function pointers, triggers a call/cast/delete path, and FileCheck or exit status verifies whether CFI traps, reports, or permits execution.

## Dependencies
Depends on CFI lit substitutions such as `%clangxx_cfi`, `%clang_cfi`, `%clangxx_cfi_diag`, `%clangxx_cfi_dso`, `%expect_crash`, `%run`, `FileCheck`, and often `utils.h`, C++ ABI support, shared-library loading, or sanitizer stats tooling.

## Integration Points
Integration point is compiler-rt CFI end-to-end testing: this file links frontend instrumentation, LTO/type metadata, runtime CFI checks, sanitizer diagnostics, and platform feature gating into one executable scenario.

## Risks
Risks include target ABI differences in vtable layout, optimizer/devirtualization changing where checks are emitted, diagnostic text drift, shared-library loader behavior, and tests that intentionally execute undefined behavior to reach the sanitizer check.

## Test/Build Signals
there are no embedded RUN directives; this file is consumed by surrounding CMake/lit or included by peer tests; success is mostly encoded as process exit status or assertions rather than CHECK output.
