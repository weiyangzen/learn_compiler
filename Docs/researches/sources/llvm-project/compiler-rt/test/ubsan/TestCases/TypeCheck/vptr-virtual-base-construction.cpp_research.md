# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/vptr-virtual-base-construction.cpp
## Purpose
Exercises UBSan vptr/type-check instrumentation for C++ dynamic type validation and ABI-sensitive virtual table scenarios.

## Important APIs and Data Structures
- Functions/callbacks: `main`.
- Types/classes/enums: `A`, `B`, `C`, `D`.
- Sanitizer/API surface under test: `vptr`, `no-recover:vptr`.

## Control Flow
- Lit expands 2 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`.
- Sanitizer modes exercised: `vptr`, `no-recover:vptr`.
- Required lit features: `cxxabi`.
- Unsupported targets/features: `target={{.*(windows-msvc|android).*}}`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.

## Risks
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- vptr tests are ABI-sensitive and may depend on Itanium C++ ABI behavior, ptrauth support, or RTTI/vtable layout details.

## Test and Build Signals
- Primary signal is lit executing 2 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -frtti -fsanitize=vptr -fno-sanitize-recover=vptr %s -o %t`.
- Lit requires: `cxxabi`.
- Lit unsupported markers: `target={{.*(windows-msvc|android).*}}`.
