# Research: sources/llvm-project/clang/cmake/caches/release_cpack_pre_build_strip_lto.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/release_cpack_pre_build_strip_lto.cmake`
Packaging helper script run before CPACK archives are built: globs static archives under the temporary install tree and strips `.llvm.lto` sections with the just-built `llvm-strip`. Its role is reducing package artifacts after LTO-enabled release builds. Risk is command success not being checked explicitly, and the glob only covers top-level `lib/*.a`.
