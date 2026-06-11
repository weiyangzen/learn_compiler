# Research: sources/llvm-project/llvm/include/llvm/CodeGen/FixupStatepointCallerSaved.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/FixupStatepointCallerSaved.h`
- Purpose: machine pass declaration for fixing caller-saved handling around statepoints.
- Important symbols: `FixupStatepointCallerSavedPass` is optional and exposes `run`.
- Dependencies/integration: new-PM machine pass, GC/statepoint-specific.
- Risks/study notes: statepoint register preservation is correctness-critical for GC and deoptimization; implementation details are necessary to understand exact rewrites.
