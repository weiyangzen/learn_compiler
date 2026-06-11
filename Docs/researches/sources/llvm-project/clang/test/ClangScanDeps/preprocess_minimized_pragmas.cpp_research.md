# Research: sources/llvm-project/clang/test/ClangScanDeps/preprocess_minimized_pragmas.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/preprocess_minimized_pragmas.cpp`
Checks preprocessing minimization with pragma-based include aliasing, both with and without Microsoft extensions. The visible file just includes `preprocess_minimized_pragmas.h`; the real signal is in expected dependency lists where `c_alias.h` remains literal without MS mode but resolves to `c.h` with MS mode, covering pragma token handling in minimized scans.
