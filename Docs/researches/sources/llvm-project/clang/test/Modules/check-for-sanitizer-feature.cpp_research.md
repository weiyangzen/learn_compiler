# Research: sources/llvm-project/clang/test/Modules/check-for-sanitizer-feature.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/check-for-sanitizer-feature.cpp`
Purpose: tests which sanitizer flags affect module hashing/rebuilds and PCH compatibility. Key configs: `-fsanitize=address` versus benign UBSan/CFI flags, `__has_feature(address_sanitizer)`, `HAS_ASAN`. Role: module-context hash correctness regression. Risk: distinguishes AST-affecting sanitizer features from codegen-only ones.
