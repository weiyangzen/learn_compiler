# Research: sources/llvm-project/clang/test/SemaTemplate/temp_explicit_cxx0x.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_explicit_cxx0x.cpp`
Purpose: C++11-specific reduced regression for explicit-instantiation placement. Symbols are `N1::X0`, `N1::Inner::X1`, and global `X2`; integration is verifying modern-mode errors for out-of-namespace explicit instantiations. Study note: this is the compact follow-up to legacy-warning behavior tested in `temp_explicit.cpp`.
