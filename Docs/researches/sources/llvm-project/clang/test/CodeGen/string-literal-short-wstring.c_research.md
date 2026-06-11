# Research: sources/llvm-project/clang/test/CodeGen/string-literal-short-wstring.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/string-literal-short-wstring.c`
Purpose: checks literal encoding when `wchar_t` is `unsigned short`, including ABI-specific linkage for wide string constants. It validates UTF-8 emission for narrow strings, UTF-16 emission for `L"..."`, and multichar literal truncation (`'ab'` to `'b'`). Risk is target ABI changing constant linkage/alignment or wrong UTF conversion.
