# Research: sources/llvm-project/clang/test/PCH/reinclude1.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/reinclude1.h`
Header defines namespace `A` with `x` and `y`, plus a variable `foo` and a self-mapping macro `#define foo foo`. The self-macro is a useful stressor for serialization of harmless but odd macro definitions. Integration role is providing state for the reinclude test.
