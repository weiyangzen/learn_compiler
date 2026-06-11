# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/init-capture.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/init-capture.cpp`
Purpose: C++20/C++2a coverage for lambda init-capture packs, both valid pack captures and invalid uses outside their expansion scope. The core symbols are pack init-captures `[..., xs = args]`, ` [&...x = t]`, variable templates `x` / `y`, and failing `static_assert`s; integration is into lambda parsing, scope management, pack-expansion rules, and constexpr evaluation, with the main study point being that capture packs are only expandable where the language explicitly permits it.
