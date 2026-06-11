# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-new-checks.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-new-checks.cpp`
Purpose: validate alignment sanitizer checks around `new`, `new[]`, placement new, constructor default arguments, inherited construction, and vector types. `func_01`-`func_15` ensure checks appear exactly once per allocation/use site and include both object-alignment and nested allocation checks where needed (`S3`). Risk area is duplicated or omitted checks when constructors or placement forms obscure the allocation boundary.
