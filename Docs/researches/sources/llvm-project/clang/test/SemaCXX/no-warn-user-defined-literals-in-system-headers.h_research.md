# Research: sources/llvm-project/clang/test/SemaCXX/no-warn-user-defined-literals-in-system-headers.h

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-warn-user-defined-literals-in-system-headers.h`
Support header for the previous test; it declares `operator "" foo(const char *)` using a reserved suffix from a system-header location. Its only role is to provide the “should not warn” half of the system-header behavior.
