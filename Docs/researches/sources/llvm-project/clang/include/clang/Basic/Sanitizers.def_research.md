# Research: sources/llvm-project/clang/include/clang/Basic/Sanitizers.def

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Sanitizers.def`
- Purpose: master X-macro list for all sanitizer flags and groups accepted by `-fsanitize=` / `-fno-sanitize=`. It defines individual sanitizers and grouped aliases such as `MemTag`, `Nullability`, `CFI`, `Undefined`, `Integer`, `Bounds`, and `All`.
- Dependencies/integration/risk: consumed by `Sanitizers.h` and likely command-line/diagnostic code to generate enums, masks, parsers, and serializers. This file is configuration-critical: group aliases encode semantic expansion, so mistakes here change command-line behavior and potentially ABI/runtime instrumentation combinations.
