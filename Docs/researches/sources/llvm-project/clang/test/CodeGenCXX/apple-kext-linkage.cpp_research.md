# Research: sources/llvm-project/clang/test/CodeGenCXX/apple-kext-linkage.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-linkage.cpp`
- Purpose: Checks linkage adjustments under `-fapple-kext`.
- Key points: inline/local template code like `f`, `ident`, and `Derived` destructors/operators delete are internal, while explicit instantiation `template void bar<int>();` still gets external linkage. Study note: kext mode tightens linkage for many definitions to avoid unwanted kernel exports.
