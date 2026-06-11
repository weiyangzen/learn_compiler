# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-constexpr-if.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-constexpr-if.cpp`
Purpose: ensures `if constexpr` discards dead branches before IR emission, including in block literals. Important symbols are `should_be_used_*`, `should_not_be_used`, `A::operator bool`, and `BlockThisCapture::S::m`; checks confirm only live calls appear and that block capture code for `b=false` keeps only `foo()`. Risk/study note: this is a front-end constant-evaluation pruning test, not runtime branch optimization.
