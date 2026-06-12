# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/common-trampoline-alignment.cpp
## Purpose
Exercises an XRay compiler-rt runtime or instrumentation behavior through lit RUN lines, `clang_xray` builds, runtime execution, and FileCheck expectations.

## Important APIs and Data Structures
- Functions/callbacks: `no_alignment`, `main`, `f`, `noarg`, `arg1`.
- Special builtins/attributes/language features: `xray_interface`, `xray_never_instrument`, `__attribute__((weak))`, `xray_always_instrument`, `__attribute__((noinline))`, `xray_log_args`.

## Control Flow
- Lit expands 3 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 2 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `"xray/xray_interface.h"`, `<stdio.h>`, `<xmmintrin.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `env`.
- Required lit features: `x86_64-target-arch`, `built-in-llvm-tree`.

## Integration Points
- Integrates with XRay compiler instrumentation and runtime logging through `%clang_xray`, XRay attributes, and runtime options such as `XRAY_OPTIONS` or `__xray_default_options`.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- XRay tests are sensitive to architecture support, runtime logging paths, and symbolization/patching timing.

## Test and Build Signals
- Primary signal is lit executing 3 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx_xray -std=c++11 %s -o %t`.
- FileCheck prefixes present: `CHECK`.
- Lit requires: `x86_64-target-arch`, `built-in-llvm-tree`.
