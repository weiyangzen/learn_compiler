# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/systemz.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/systemz.h`
Provides the full SystemZ JITLink relocation model plus inline fixup application, GOT/PLT stub building, and table-manager helpers. Important symbols are `EdgeKind_systemz`, `applyFixup`, `createAnonymousPointer`, `createPointerJumpStubBlock`, `GOTTableManager`, `PLTTableManager`, and `optimizeGOTAndStubAccesses`; dependencies include `TableManager.h`, `JITLink.h`, endian helpers, and `orc::ExecutorAddr`, and this file sits directly on the object-linking hot path. Risks: many range/alignment checks are architecture-specific and easy to break, GOT symbol presence is enforced by `assert`, sections are created with `Read|Exec` even for GOT, and existing-instruction bitfield rewrites (`Pointer20`, `Delta20FromGOT`, `Delta12dbl`) require exact encoding knowledge.
