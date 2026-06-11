# Research: sources/llvm-project/llvm/include/llvm/CodeGen/FaultMaps.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/FaultMaps.h`
- Purpose: support for collecting and emitting the `FaultMaps` section describing faulting operations and their handlers.
- Important symbols: `FaultKind` enumerates load/load-store/store; `recordFaultingOp` captures label pairs; `FunctionInfos` maps function labels to ordered `FaultInfo` vectors using a stable-name comparator; `serializeToFaultMapSection` emits the section.
- Dependencies/integration: uses `AsmPrinter`, `MCSymbol`, `MCExpr`; relevant to binary tooling/runtime support that needs fault-to-handler metadata.
- Risks/study notes: stable ordering is explicitly for FileCheck-friendly tests; label/offset expressions imply deferred assembly-time evaluation; function association is by symbol key, not higher-level IR identity.
