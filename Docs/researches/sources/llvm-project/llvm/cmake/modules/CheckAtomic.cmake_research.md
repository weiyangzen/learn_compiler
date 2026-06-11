# Research: sources/llvm-project/llvm/cmake/modules/CheckAtomic.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/CheckAtomic.cmake`
- Purpose: probes whether the host toolchain supports `std::atomic` and whether `libatomic` is required for normal and 64-bit atomics.
- Important symbols/configuration: helper functions `check_working_cxx_atomics`, `check_working_cxx_atomics64`; result vars `HAVE_CXX_ATOMICS_WITHOUT_LIB`, `HAVE_CXX_ATOMICS_WITH_LIB`, `HAVE_CXX_ATOMICS64_WITHOUT_LIB`, `HAVE_CXX_ATOMICS64_WITH_LIB`, `LLVM_ATOMIC_LIB`, `LLVM_HAS_ATOMICS`.
- Dependencies/integration: uses `CheckCXXSourceCompiles` and `CheckLibraryExists`; consults linker-detection vars like `LLVM_LINKER_IS_GNULD/GOLD/LLD/MOLD` to choose `--push-state,--as-needed` wrapping for `-latomic`.
- Risks/study notes: only GCC-compatible, XL, and MSVC branches are handled explicitly; other compilers fall through without setting all variables. `LLVM_HAS_ATOMICS` tests legacy builtin atomics separately from `std::atomic`, so thread-safety warnings may not exactly match modern C++ atomics capability.
