# Research: sources/llvm-project/clang/test/SemaCXX/overload-value-dep-arg.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overload-value-dep-arg.cpp`
Simple template case ensuring a value-dependent pointer argument converted via `reinterpret_cast<unsigned long>` selects the intended overload without diagnostics. Purpose is to keep dependent arguments from confusing overload resolution. Low risk.
