# Research: sources/llvm-project/clang/test/SemaCXX/unaddressable-functions.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unaddressable-functions.cpp`
- Purpose: tests when overloaded / constrained functions cannot have their address taken because of `enable_if`, access control, or `unavailable`.
- Important symbols/config: namespaces `access_control`, `unavailable`, `template_deduction`, `template_template_deduction`, `pointer_equality`; frequent `reinterpret_cast`, `auto Ptr = foo`, and template argument deduction through `call` / `callMem`.
- Dependencies/integration: covers Clang’s overload resolution plus addressability checks for free functions, static members, non-static members, and equality comparisons against function pointers.
- Risks/study notes: it is specifically about “callable overload exists” versus “overload is addressable/accessible”. Changes in overload filtering order can easily regress deduction or produce the wrong diagnostic kind.
