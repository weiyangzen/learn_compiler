# Research: sources/llvm-project/clang/test/PCH/pch__VA_ARGS__.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch__VA_ARGS__.h`
Minimal header declaring `void f(int X);`, used only to build the PCH for the `__VA_ARGS__` regression. It keeps the test focused on post-PCH macro parsing rather than header content. Integration role is inert PCH payload.
