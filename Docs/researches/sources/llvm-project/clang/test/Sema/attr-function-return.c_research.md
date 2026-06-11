# Research: sources/llvm-project/clang/test/Sema/attr-function-return.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-function-return.c`
Purpose: x86_64-supported-path test for `function_return`. Important cases are accepted `"keep"`/`"thunk-extern"`, warned-but-parsed unsupported modes (`"thunk"`, `"thunk-inline"`, `"invalid"`), wrong argument type/arity, and wrong subject kind on a variable. Integration role: checks target-specific argument validation distinct from mere attribute availability. Study note: some strings are known syntactically but intentionally unsupported semantically on this target.
