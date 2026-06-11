# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p1-cxx11.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p1-cxx11.cpp`
Purpose: C++11-specific member-access template-id lookup tests. Important symbols: global `set` template, `Value::set`, `rdar9915664::A/B/C/D`, `PR11856::Foo/Foo2`. Dependencies/integration: class member access parsing where `<` may start template args and inherited/member lookup interacts with outer scope. Risks/study notes: mostly positive in C++11 mode; contrasts with stricter C++98 behavior in the non-`-cxx11` sibling.
