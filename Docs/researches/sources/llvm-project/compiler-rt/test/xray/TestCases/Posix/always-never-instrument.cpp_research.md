# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/always-never-instrument.cpp
## Purpose
Exercises an XRay compiler-rt runtime or instrumentation behavior through lit RUN lines, `clang_xray` builds, runtime execution, and FileCheck expectations.

## Important APIs and Data Structures
- Functions/callbacks: `__xray_NeverInstrumented`, `main`.

## Control Flow
- Lit expands 10 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `FileCheck`.
- Required lit features: `built-in-llvm-tree`.
- Unsupported targets/features: `armhf-linux`.

## Integration Points
- Integrates with XRay compiler instrumentation and runtime logging through `%clang_xray`, XRay attributes, and runtime options such as `XRAY_OPTIONS` or `__xray_default_options`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- XRay tests are sensitive to architecture support, runtime logging paths, and symbolization/patching timing.

## Test and Build Signals
- Primary signal is lit executing 10 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `echo "fun:main" > %tmp-always.txt`.
- Lit requires: `built-in-llvm-tree`.
- Lit unsupported markers: `armhf-linux`.
