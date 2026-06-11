# Research: sources/llvm-project/clang/test/CodeGenCXX/address-space-of-this.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-of-this.cpp`
- Purpose: Expected-failure test documenting that address-space-qualified C++ methods/constructors are not yet supported in this SPIR configuration.
- Key points: `MyType(int) __attribute__((address_space(10)))` and global `m` in AS10 would ideally lower via an `addrspacecast` call to the constructor. Risks/study notes: the `XFAIL: *` and FIXME are the main content; this file serves as a feature gap marker rather than a passing regression.
