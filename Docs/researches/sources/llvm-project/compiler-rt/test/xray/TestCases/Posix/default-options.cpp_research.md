# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/default-options.cpp
## Purpose
Exercises an XRay compiler-rt runtime or instrumentation behavior through lit RUN lines, `clang_xray` builds, runtime execution, and FileCheck expectations.

## Important APIs and Data Structures
- Functions/callbacks: `main`, `__xray_default_options`, `always`.
- Special builtins/attributes/language features: `__attribute__((xray_never_instrument))`, `xray_mode`, `__attribute__((xray_always_instrument))`.

## Control Flow
- Lit expands 3 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 1 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clang`, `%clang_xray`, `%run`, `FileCheck`, `rm`, `mkdir`, `cd`.
- Required lit features: `built-in-llvm-tree`.
- Unsupported targets/features: `ppc`.

## Integration Points
- Integrates with XRay compiler instrumentation and runtime logging through `%clang_xray`, XRay attributes, and runtime options such as `XRAY_OPTIONS` or `__xray_default_options`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- XRay tests are sensitive to architecture support, runtime logging paths, and symbolization/patching timing.

## Test and Build Signals
- Primary signal is lit executing 3 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `rm -fr %t && mkdir %t && cd %t`.
- FileCheck prefixes present: `CHECK`.
- Lit requires: `built-in-llvm-tree`.
- Lit unsupported markers: `ppc`.
