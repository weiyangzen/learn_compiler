# Research: sources/llvm-project/clang/test/SemaCXX/local-classes.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/local-classes.cpp`
- `Purpose / integration`: Small acceptance suite for local-class semantics in control flow, default arguments, templates, and avoiding accidental ODR-use of local consts.
- `Key points`: `PR6382` checks jumping past a block with a local class; `PR6383` covers a local functor; `Templates::f` uses a template parameter in a local static function; `PR25627` ensures default arguments referencing `X<N>` do not improperly odr-use `N`. Mostly parser/sema stability around local types.
