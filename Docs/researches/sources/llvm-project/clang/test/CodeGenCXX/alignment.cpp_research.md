# Research: sources/llvm-project/clang/test/CodeGenCXX/alignment.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/alignment.cpp`
- Purpose: Large regression suite for access and memcpy alignment inference across packed/aligned inheritance, bit-fields, virtual bases, and ABI-compat modes.
- Key points: `test0` checks bit-field load/store alignment for `B` and packed/aligned derived `C`, with behavior varying under `-fclang-abi-compat=6.0` versus latest; `test1` checks memcpy alignment when copying `Array` members from direct, virtual-base, and derived layouts. Risks/study notes: this file is mostly about how Clang infers safe access alignment from static type, offset, variable alignment, and ABI-compat settings; the PS4/PS5 triples intentionally follow old compatibility behavior.
