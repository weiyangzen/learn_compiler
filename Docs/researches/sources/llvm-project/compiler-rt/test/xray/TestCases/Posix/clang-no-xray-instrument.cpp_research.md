# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/clang-no-xray-instrument.cpp
## Purpose
Exercises an XRay compiler-rt runtime or instrumentation behavior through lit RUN lines, `clang_xray` builds, runtime execution, and FileCheck expectations.

## Important APIs and Data Structures
- Special builtins/attributes/language features: `xray_always_instrument`.

## Control Flow
- Lit expands 2 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `CHECK` comments encode 2 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `FileCheck`, `not`.
- Required lit features: `built-in-llvm-tree`.

## Integration Points
- Integrates with XRay compiler instrumentation and runtime logging through `%clang_xray`, XRay attributes, and runtime options such as `XRAY_OPTIONS` or `__xray_default_options`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- XRay tests are sensitive to architecture support, runtime logging paths, and symbolization/patching timing.

## Test and Build Signals
- Primary signal is lit executing 2 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fno-xray-instrument -c %s -o %t.o`.
- FileCheck prefixes present: `CHECK`, `CHECK-NOT`.
- Lit requires: `built-in-llvm-tree`.
