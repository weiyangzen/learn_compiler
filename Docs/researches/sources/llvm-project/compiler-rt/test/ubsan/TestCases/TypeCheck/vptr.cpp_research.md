# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/vptr.cpp
## Purpose
Exercises UBSan vptr/type-check instrumentation for C++ dynamic type validation and ABI-sensitive virtual table scenarios.

## Important APIs and Data Structures
- Functions/callbacks: `f`, `v`, `g`, `main`, `access_p`.
- Types/classes/enums: `S`, `T`, `U`, `V`, `W`, `subobject`, `of`.
- Sanitizer/API surface under test: `null`, `vptr`.

## Control Flow
- Lit expands 35 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 51 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<new>`, `<typeinfo>`, `<assert.h>`, `<stdio.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`, `env`.
- Sanitizer modes exercised: `null`, `vptr`.
- Required lit features: `stable-runtime, cxxabi`.
- Unsupported targets/features: `target={{.*windows-msvc.*}}`, `android`, `target={{.*openbsd.*}}`, `target={{.*freebsd.*}}`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- Connects to runtime suppression parsing and symbolization; function names and stack frames must remain stable enough for suppression matching.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- vptr tests are ABI-sensitive and may depend on Itanium C++ ABI behavior, ptrauth support, or RTTI/vtable layout details.

## Test and Build Signals
- Primary signal is lit executing 35 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -frtti -fsanitize=null,vptr -fno-sanitize-memory-param-retval -g %s -O3 -o %t -mllvm -enable-tail-merge=false`.
- FileCheck prefixes present: `CHECK-MEMBER`, `CHECK-`, `CHECK-MEMFUN`, `CHECK-DOWNCAST`, `CHECK-OFFSET`, `CHECK-INVALID-MEMBER`, `CHECK-NULL-MEMFUN`, `CHECK-DYNAMIC`, `CHECK-LOC-SUPPRESS`, `CHECK-LOC-SUPPRESS-NEXT`, `CHECK-MEMBER-NEXT`, `CHECK-L`, `... 5 more omitted for brevity.`.
- Lit requires: `stable-runtime, cxxabi`.
- Lit unsupported markers: `target={{.*windows-msvc.*}}`, `android`, `target={{.*openbsd.*}}`, `target={{.*freebsd.*}}`.
