# Research: sources/llvm-project/clang/test/Sema/mrtd.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/mrtd.c`
- Purpose: validates `-mrtd` / `stdcall` interactions on i386, including redeclarations, variadic rejection, and function-pointer type identity.
- Key symbols: `nonvariadic*`, `variadic`, function pointers `a` through `d`, conditional expectations under `MRTD`.
- Integration/risk/study: this is calling-convention merging logic in Sema; note that variadics degrade `stdcall` support to warnings.
