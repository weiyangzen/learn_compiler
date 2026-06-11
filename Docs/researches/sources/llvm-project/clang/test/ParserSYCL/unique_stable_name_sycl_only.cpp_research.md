# Research: sources/llvm-project/clang/test/ParserSYCL/unique_stable_name_sycl_only.cpp

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/ParserSYCL/unique_stable_name_sycl_only.cpp`
Purpose: ensures `__builtin_sycl_unique_stable_name` is only treated specially in SYCL modes; outside SYCL it parses like an ordinary identifier followed by a function-style cast/type construction. Integration role: mode-gating regression test for builtin availability. Risks/study notes: the split verify prefixes (`notsycl`, `sycl`) are the key mechanism here.
