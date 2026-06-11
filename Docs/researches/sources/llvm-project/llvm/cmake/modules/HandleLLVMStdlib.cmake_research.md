# Research: sources/llvm-project/llvm/cmake/modules/HandleLLVMStdlib.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/HandleLLVMStdlib.cmake`
- Purpose: applies user requests to use libc++ and/or statically link the C++ standard library.
- Important symbols/configuration: guard `LLVM_STDLIB_HANDLED`; option-driven flags `LLVM_ENABLE_LIBCXX`, `LLVM_STATIC_LINK_CXX_STDLIB`; probe results `CXX_COMPILER_SUPPORTS_STDLIB`, `CXX_LINKER_SUPPORTS_STDLIB`, `LLVM_LIBCXX_USED`.
- Dependencies/integration: includes `DetermineGCCCompatible`, `CheckCXXCompilerFlag`, `CheckLinkerFlag`; mutates `CMAKE_CXX_FLAGS` and linker flags early in configuration.
- Risks/study notes: only GCC-compatible compilers are explicitly supported; unsupported compilers just warn. Static stdlib linking is applied only to linker flags, not compile flags, which is correct but worth remembering when tracing effect.
