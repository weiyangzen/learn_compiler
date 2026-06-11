# Research: sources/llvm-project/clang/test/CodeGen/windows-swiftcall.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-swiftcall.c`
Comprehensive Windows `swiftcall` ABI test covering indirect results, `swiftself`, `swifterror`, small/large aggregates, unions, vectors, and legalization splits. The `TEST(TYPE)` macro generates return/take/call-triplets for many types; integration role is Clang ABI lowering for Swift interop, and the main risk is exact aggregate decomposition and alignment-sensitive IR checks.
