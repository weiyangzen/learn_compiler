# Research: sources/llvm-project/clang/test/APINotes/extern-context.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/extern-context.cpp`
- Purpose: verifies APINotes matching for declarations inside `extern "C"` / `extern "C++"` scopes.
- Important symbols/config: four AST-dump runs filtering each symbol; `CHECK` expects `UnavailableAttr` messages distinct for each linkage-context symbol/function.
- Dependencies/integration: includes `ExternCtx.h`.
- Risks/study notes: demonstrates that linkage context does not prevent note application but does affect matching granularity.
