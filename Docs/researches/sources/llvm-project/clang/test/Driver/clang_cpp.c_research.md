# Research: sources/llvm-project/clang/test/Driver/clang_cpp.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/clang_cpp.c`
- Purpose: ensures `-include` is not duplicated when `-save-temps` is used.
- Important config: `%clang -S -o - ... -include %t.h -save-temps -###`; `CHECK` then `CHECK-NOT` for a second `-include`.
- Integration role: guards driver temp-pipeline rewriting.
- Risk/study note: very narrow regression test; failure likely means duplicated preprocessor state across temp jobs.
