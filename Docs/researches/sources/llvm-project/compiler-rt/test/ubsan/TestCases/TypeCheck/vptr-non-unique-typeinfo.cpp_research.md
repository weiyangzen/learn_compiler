# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/vptr-non-unique-typeinfo.cpp
## Purpose
Exercises UBSan vptr/type-check instrumentation for C++ dynamic type validation and ABI-sensitive virtual table scenarios.

## Important APIs and Data Structures
- Functions/callbacks: `~X`, `main`.
- Types/classes/enums: `X`.
- Sanitizer/API surface under test: `vptr`, `no-recover:vptr`.

## Control Flow
- Lit expands 4 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `BUILD_SO`, allowing one source to cover multiple runtime scenarios.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `mkdir`, `cd`.
- Sanitizer modes exercised: `vptr`, `no-recover:vptr`.
- Required lit features: `cxxabi`.
- Unsupported targets/features: `target={{.*(windows|android).*}}`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.

## Risks
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- vptr tests are ABI-sensitive and may depend on Itanium C++ ABI behavior, ptrauth support, or RTTI/vtable layout details.

## Test and Build Signals
- Primary signal is lit executing 4 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `mkdir -p %t.dir && cd %t.dir`.
- Lit requires: `cxxabi`.
- Lit unsupported markers: `target={{.*(windows|android).*}}`.
