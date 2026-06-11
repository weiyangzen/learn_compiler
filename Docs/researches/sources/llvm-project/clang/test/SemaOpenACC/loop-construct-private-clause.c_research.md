# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-private-clause.c

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-private-clause.c`
C-mode validation for `loop private(...)` variable-list parsing and variable-reference classification. It accepts scalars, pointers, arrays, sub-arrays (`[:]`, `[2:]`, `[2:1]`), array elements, globals, parameters, complete composites, and composite members, while rejecting arbitrary expressions, invalid dereferences, and pointer sub-arrays whose length cannot be inferred; it also checks range overflow on fixed arrays such as `ArrayParam[2:5]`. Integration-wise this exercises OpenACC variable-reference analysis in the C front end, with risk centered on distinguishing arrays vs pointers after parameter adjustment and on preserving correct diagnostics for composite/member forms.
