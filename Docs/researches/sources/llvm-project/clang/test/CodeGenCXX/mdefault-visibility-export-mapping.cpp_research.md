# Research: sources/llvm-project/clang/test/CodeGenCXX/mdefault-visibility-export-mapping.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mdefault-visibility-export-mapping.cpp`
Exercises AIX export-mapping on ordinary functions, destructors, and template instantiations for unspecified-visibility `B<T>` versus default-visible `C<T>`, plus an out-of-line destructor `D::~D()`. The checks distinguish emitted definitions from `extern template` declarations and ensure default visibility maps to `dllexport` only under the configured modes; study notes: this file is about symbol decoration policy, not behavior, and is sensitive to constructor/destructor alias emission details.
