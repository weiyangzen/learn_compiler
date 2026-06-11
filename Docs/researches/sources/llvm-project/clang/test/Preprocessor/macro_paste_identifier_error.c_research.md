# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_identifier_error.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_identifier_error.c`
Purpose: MS-extension test that invalid-looking identifier pastes can still form declarations when warnings are disabled. Important symbol is `#define foo a ## b ## = 0`, producing `int ab = 0;`. Integration role: checks `-fms-extensions` plus `-Wno-invalid-token-paste` behavior in both C and assembler-with-cpp. Study note: this is compatibility-driven, not standard-conforming behavior.
