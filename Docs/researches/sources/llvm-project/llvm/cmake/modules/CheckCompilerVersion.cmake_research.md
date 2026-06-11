# Research: sources/llvm-project/llvm/cmake/modules/CheckCompilerVersion.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/CheckCompilerVersion.cmake`
- Purpose: enforces LLVM minimum and near-future “soft error” compiler/libstdc++ version policy at configure time.
- Important symbols/configuration: thresholds `GCC_MIN`, `CLANG_MIN`, `APPLECLANG_MIN`, `MSVC_MIN`, `LIBSTDCXX_MIN` and corresponding `*_SOFT_ERROR`; guard vars `LLVM_COMPILER_CHECKED`, `LLVM_FORCE_USE_OLD_TOOLCHAIN`, `LLVM_TEMPORARILY_ALLOW_OLD_TOOLCHAIN`.
- Dependencies/integration: uses `CheckCXXSourceCompiles`; integrates early into `HandleLLVMOptions.cmake`. Clang-on-non-libc++ additionally probes `_GLIBCXX_RELEASE` from headers; clang-cl checks simulated MSVC version.
- Risks/study notes: this file deliberately encodes project policy, not just technical capability. The MSVC 16.4 miscompile block is a hard configuration blocker unless explicitly overridden.
