# Research: sources/llvm-project/clang/test/CXX/drs/cwg4xx.cpp

Source group: `group-005095-46f833d3a5a8`
Grouped report: `Docs/researches/groups/group-005095-46f833d3a5a8_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg4xx.cpp`
Purpose: large `-verify` regression suite for CWG issues 400-499, covering lookup, access, templates, exception rules, initialization, destructor syntax, overload resolution, conditionals, `offsetof`, ADL, null pointer rules, and more across language modes.

Important symbols/configuration: compatibility `static_assert`, local `size_t`, forward-declared `std::type_info`, and dozens of issue namespaces (`cwg400`..`cwg499`). Many tests key behavior to `since-cxx11`, `since-cxx17`, or `since-cxx20`, and several use deleted functions, rvalue refs, `alignas`, `decltype`, or `nullptr`.

Dependencies/integration: heavily dependent on Clang’s `-verify` prefix machinery and front-end builtins. It spans parse/Sema/constant-eval rather than codegen.

Risks/study notes: like `cwg3xx.cpp`, this is a high-noise aggregate file with many `FIXME`s documenting accepted-invalid behavior, missing diagnostics, or wording mismatches. Study by subsystem: access/default args (`cwg401`, `cwg418`), dependent lookup/template keyword use (`cwg431`), throw/delete rules (`cwg428`, `cwg429`, `cwg479`), and name qualification/friend semantics (`cwg445`, `cwg482`, `cwg490`).
