# Research: sources/llvm-project/clang/test/Lexer/has_feature_speculative_load_hardening.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_speculative_load_hardening.cpp`
Purpose: verifies `__has_feature(speculative_load_hardening)` under `-mspeculative-load-hardening`. Important symbols/config: compares enabled, disabled, and default runs. Dependencies/integration: PP feature tied to target codegen hardening flag. Risks/study notes: confirms default-off behavior.
