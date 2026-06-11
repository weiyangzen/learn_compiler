# Research: sources/llvm-project/clang/test/CXX/drs/cwg6xx.cpp

Source group: `group-005095-46f833d3a5a8`
Grouped report: `Docs/researches/groups/group-005095-46f833d3a5a8_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg6xx.cpp`
Purpose: large `-verify` suite for CWG issues 600-696, mixing numeric constant rules, friend access, rvalue refs, dependent names, `decltype`, `alignas`, `constexpr`, casts, incomplete-type restrictions, lambda capture, explicit instantiation, and overload resolution.

Important symbols/configuration: compatibility `static_assert`, local `std::type_info`/`size_t`, and issue namespaces `cwg600`..`cwg696`. Many sections are C++11+ only and heavily use modern core-language features (`nullptr`, `alignof`, lambdas, defaulted/deleted functions, trailing return types, variadics).

Dependencies/integration: pure front-end regression harness using multi-prefix `-verify`. Some tests intentionally encode current Clang diagnostics for open or partially resolved issues.

Risks/study notes: several namespaces are marked `partial`, `open`, or contain `FIXME`s, so failures may reflect ongoing standards interpretation as much as outright bugs. Study clusters: reference/rvalue rules (`cwg606`, `cwg641`, `cwg664`), dependent lookup and `typename` (`cwg666`, `cwg673`), incomplete types in type-specifiers/casts (`cwg686`), and modern constexpr/literal-type rules (`cwg644`, `cwg647`, `cwg684`).
