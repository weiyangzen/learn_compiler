# Research: sources/llvm-project/clang/test/Preprocessor/init-ve.c

Source group: `group-006025-df2e8bf0c7ca`
Grouped report: `Docs/researches/groups/group-006025-df2e8bf0c7ca_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-ve.c`
- Purpose: comprehensive predefined-macro snapshot for NEC Aurora VE in hosted, freestanding, and C++ modes.
- Important symbols/configuration: checks LP64 little-endian model, `__NEC__`, `__ve__`, Linux/Unix macros, 16-byte `long double` with IEEE quad constants, unsigned `wchar_t`/`wint_t`, extensive `printf`/`scanf` format helper macros, and negative defaults such as no `__FAST_MATH__`, `__OPTIMIZE__`, `__VECTOR__`, or PPC-style long-double markers; mode-specific checks include `__STDC_HOSTED__` and `__STDCPP_DEFAULT_NEW_ALIGNMENT__`.
- Dependencies: `%clang_cc1`, `FileCheck`, `-triple=ve`, `-ffreestanding`, and `-x c++`.
- Integration role: serves as the ABI/reference snapshot for VE target macro emission, especially for libc headers and portability layers relying on GCC-compatible width/format macros.
- Risks: very literal and wide-ranging, so any frontend default change can cause broad churn; mixing hosted/freestanding and C++ in one file increases maintenance surface.
- Study notes: this file is unusually rich in `__*FMT*__` macros; it also shows VE uses quad `long double` without defining `__LONGDOUBLE128`/`__LONG_DOUBLE_128__`, which matters when comparing it to PPC-family tests.
