# Research: sources/llvm-project/clang/test/Sema/alias-unused-win.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/alias-unused-win.cpp`
Unused-warning behavior for aliases on MS ABI targets. It checks that aliased static functions may still warn as unused when mangled target names do not let Clang connect use-sites cleanly, especially in C++ and overloadable cases, referencing issue `#88593`. Study note: unlike ELF alias tests, this file is mainly about name mangling and “used” marking under Windows-style symbols.
