# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/vptr-corrupted-vtable-itanium.cpp
## Purpose
Exercises UBSan vptr/type-check instrumentation for C++ dynamic type validation and ABI-sensitive virtual table scenarios.

## Important APIs and Data Structures
- Functions/callbacks: `v`, `main`.
- Types/classes/enums: `S`, `VtablePrefix`.
- Sanitizer/API surface under test: `vptr`, `no-recover:vptr`.

## Control Flow
- Lit expands 2 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `__has_feature`, allowing one source to cover multiple runtime scenarios.
- `CHECK` comments encode 2 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<typeinfo>`, `<ptrauth.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `vptr`, `no-recover:vptr`.
- Required lit features: `stable-runtime, cxxabi`.
- Unsupported targets/features: `target={{.*windows-msvc.*}}`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- Plain `char` signedness and target integer widths can affect diagnostic spelling, so patterns often use regexes to remain portable.
- vptr tests are ABI-sensitive and may depend on Itanium C++ ABI behavior, ptrauth support, or RTTI/vtable layout details.

## Test and Build Signals
- Primary signal is lit executing 2 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -frtti -fsanitize=vptr -fno-sanitize-recover=vptr -g %s -O3 -o %t`.
- FileCheck prefixes present: `CHECK-CORRUPTED-VTABLE`, `CHECK-CORRUPTED-VTABLE-NEXT`.
- Lit requires: `stable-runtime, cxxabi`.
- Lit unsupported markers: `target={{.*windows-msvc.*}}`.
