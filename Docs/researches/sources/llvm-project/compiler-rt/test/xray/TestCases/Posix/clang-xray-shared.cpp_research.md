# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/clang-xray-shared.cpp
## Purpose
Exercises an XRay compiler-rt runtime or instrumentation behavior through lit RUN lines, `clang_xray` builds, runtime execution, and FileCheck expectations.

## Important APIs and Data Structures
- Special builtins/attributes/language features: `xray_always_instrument`.

## Control Flow
- Lit expands 4 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `FileCheck`.
- Required lit features: `target={{(aarch64|x86_64)-.*}}`.

## Integration Points
- Integrates with XRay compiler instrumentation and runtime logging through `%clang_xray`, XRay attributes, and runtime options such as `XRAY_OPTIONS` or `__xray_default_options`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- XRay tests are sensitive to architecture support, runtime logging paths, and symbolization/patching timing.

## Test and Build Signals
- Primary signal is lit executing 4 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fxray-instrument -fxray-shared -fPIC %s -shared -o %t.so`.
- Lit requires: `target={{(aarch64|x86_64)-.*}}`.
