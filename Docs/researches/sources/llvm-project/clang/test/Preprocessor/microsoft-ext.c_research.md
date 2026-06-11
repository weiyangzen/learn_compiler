# Research: sources/llvm-project/clang/test/Preprocessor/microsoft-ext.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/microsoft-ext.c`
Purpose: collection of MS compatibility preprocessing behaviors, including argument unpacking, token concatenation, and comma elision. Important symbols are `M2/P/M`, GoogleMock-style `GTEST_CONCAT_TOKEN_`/`GMOCK_ACTION_CLASS_`, `THIRD_ARGUMENT`/`TEST`/`WRAPPED_TEST`, `MAKE_FUNC`, and `COMMA_ELIDER`. Integration role: validates `-fms-compatibility` semantics that differ from GCC/ISO behavior, especially failure to unpack `__VA_ARGS__` unless forwarded. Study note: this file is valuable for downstream ABI/tooling compatibility because these patterns come from real Windows headers/frameworks.
