# Research: sources/llvm-project/clang/test/Sema/array-init.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-init.c`
Very broad array/aggregate initializer semantics file. It covers file-scope constant-expression rules, VLA initialization rejection, excess/braced scalar initializers, nested arrays/structs/unions, flexible array member initialization as GNU extension, char-array string rules, empty initializers, compound-literal-to-array GNU extension, and many size/compatibility regressions. Study note: this is one of the densest initializer behavior maps in the Sema suite.
