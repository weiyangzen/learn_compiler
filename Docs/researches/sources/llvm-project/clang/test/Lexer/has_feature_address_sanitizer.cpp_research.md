# Research: sources/llvm-project/clang/test/Lexer/has_feature_address_sanitizer.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_address_sanitizer.cpp`
Purpose: verifies `__has_feature(address_sanitizer)` and `__has_feature(hwaddress_sanitizer)` under sanitizer flags. Important symbols/config: expected declarations switch under `-fsanitize=address`, `kernel-address`, `hwaddress`, and `kernel-hwaddress`. Dependencies/integration: feature macros reflect instrumentation configuration, not source language. Risks/study notes: distinguishes ASan from HWASan cleanly.
