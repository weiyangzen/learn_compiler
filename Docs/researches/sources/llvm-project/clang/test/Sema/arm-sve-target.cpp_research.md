# Research: sources/llvm-project/clang/test/Sema/arm-sve-target.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-sve-target.cpp`
Target-availability test for raw SVE vector types in C++. Without TU-level SVE, direct uses of `__SVFloat32_t` and `__clang_svint32x4_t` in variables, returns, arguments, and locals are rejected, while function-local `target("sve")`/`("sve2")`/`("sve2-bitperm")` re-enable them; pointers to SVE types remain usable. Study note: type existence and value-level usability are deliberately separated.
