# Research: sources/llvm-project/clang/test/Driver/cxx20-header-units-02.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/cxx20-header-units-02.cpp`
- Purpose: tests user-facing `-fmodule-header[=user|system]` options for C++20 header units.
- Important config: user/system mode on `.hh`, `.h`, `vector`, and absolute-path input; checks emitted `-emit-header-unit`, inferred `-x`, and `.pcm` output name.
- Integration role: higher-level CLI mapping onto the header-unit machinery.
- Risk/study note: complements the `-x` test by showing the public option surface.
