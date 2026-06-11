# Research: sources/llvm-project/llvm/include/llvm/Option/OptParser.td

Source group: `group-006226-e05f9e594f56`
Grouped report: `Docs/researches/groups/group-006226-e05f9e594f56_research.md`

## `sources/llvm-project/llvm/include/llvm/Option/OptParser.td`
Purpose: TableGen schema for defining LLVM/Clang-style options and the metadata the option parser backend emits. Important symbols/configuration: `OptionKind`, built-in kinds (`KIND_FLAG`, `KIND_JOINED`, etc.), `OptionFlag`, `OptionVisibility`, `OptionGroup`, `SubCommand`, core `Option` record with aliasing/help/marshalling hooks, helper subclasses (`Flag`, `Separate`, `JoinedOrSeparate`, etc.), and frontend-marshalling mixins like `MarshallingInfo*`, `ImpliedByAnyOf`, `AlwaysEmit`, `NormalizedValues`. Dependencies: TableGen language only; downstream code generators consume these records. Integration role: source of truth for generated option tables and many `-cc1` marshalling behaviors. Risks/study notes: several fields contain raw code snippets (`code`), so generator consumers depend on stringly-typed conventions; `INPUT` and `UNKNOWN` are required sentinel defs and comments note generator-position assumptions.
