# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-nullability-cxx.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-nullability-cxx.h`
Minimal C++ system-header used by nullability tests. It defines a trivial `S` with destructor and a `foo()` that creates one, mainly to ensure system-header suppression around C++ object lifetime paths. Important detail is only `#pragma clang system_header`; there is no real API surface.
