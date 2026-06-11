# Research: sources/llvm-project/clang/test/Preprocessor/init-aarch64.c

Source group: `group-006024-e167001b2680`
Grouped report: `Docs/researches/groups/group-006024-e167001b2680_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-aarch64.c`
- Purpose: regression test for Clang’s predefined macros on AArch64-family targets by dumping `-dM` output and matching it with `FileCheck`.
- Important configuration: exercises `aarch64`, `arm64` aliasing, big- vs little-endian (`aarch64_be`), C vs C++, Darwin/iOS, Windows MSVC, ARM64EC, and `-mcmodel={tiny,small,large}`.
- Important symbols/macros:
  - Architecture identity and ABI: `__aarch64__`, `__AARCH64EL__`, `__AARCH64EB__`, `__ARM_ARCH`, `__ARM_PCS_AAPCS64`, `_LP64`, `__LP64__`.
  - Platform ABI deltas: Darwin expects 8-byte `long double` and 8-byte `__BIGGEST_ALIGNMENT__`; ELF AArch64 expects 16-byte `long double`; MSVC drops LP64 and uses 32-bit `long`; ARM64EC additionally exposes x86_64-facing compatibility macros such as `__amd64__`, `__x86_64__`, `_M_X64`, `_M_AMD64`.
  - Language/runtime macros: `__STDC_VERSION__`, `__STDCPP_DEFAULT_NEW_ALIGNMENT__`, `__STDCPP_THREADS__`, GLIBC++ `__int128` exposure in C++ mode.
  - Code model coverage: `__AARCH64_CMODEL_TINY__`, `__AARCH64_CMODEL_SMALL__`, `__AARCH64_CMODEL_LARGE__`.
- Dependencies: LLVM lit `RUN:` harness, `clang_cc1`, `FileCheck`, and `cmp`.
- Integration role: protects `TargetInfo`/preprocessor logic that feeds headers, libc/libstdc++, ABI-sensitive code, and conditional compilation for multiple AArch64 object formats.
- Risks:
  - Very brittle by design; any legitimate macro/value change needs synchronized test updates.
  - ARM64EC is especially risky because it mixes AArch64 execution with x86_64-compatible preprocessor surface.
  - Platform ABI mismatches are easy to regress: `long double`, `wchar_t`, `long`, endianness, and hosted/freestanding expectations differ sharply across ELF/Darwin/MSVC.
- Study notes: this file is best read as a matrix of “same ISA, different platform ABI.” The Darwin/MSVC/ARM64EC blocks are more informative than the raw ELF baseline because they show where Clang intentionally diverges.
