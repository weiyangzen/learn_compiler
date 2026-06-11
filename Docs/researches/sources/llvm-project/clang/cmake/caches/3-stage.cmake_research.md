# Research: sources/llvm-project/clang/cmake/caches/3-stage.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/3-stage.cmake`
Extends `3-stage-base.cmake` by exposing explicit `stage3*` targets and constraining `LLVM_TARGETS_TO_BUILD` to `Native`. Its job is orchestration rather than new policy. Risk is low; study it alongside `3-stage-base.cmake` because the include ordering makes the latter the real configuration body.
