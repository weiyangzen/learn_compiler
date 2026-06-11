# Research: sources/llvm-project/clang/test/PCH/modified-header-crash.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/modified-header-crash.h`
Minimal header containing only `int foo;`, used to build the PCH in the crash-regression test. Its simplicity isolates the header-modification check from unrelated parsing effects. Study note: this file’s role is to make PCH invalidation behavior easy to attribute.
