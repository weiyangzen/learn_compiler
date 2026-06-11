# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/MatchContext.h

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/MatchContext.h`
- Purpose: defines two matcher contexts that let generic SelectionDAG combine/match code work either on ordinary nodes (`EmptyMatchContext`) or VP nodes (`VPMatchContext`).
- Important symbols: `getRootBaseOpcode`, `match`, `getNode`, `isOperationLegal`, `isOperationLegalOrCustom`, `getNumOperands`. `VPMatchContext` additionally captures `RootMaskOp` and `RootVectorLenOp` from the root VP node.
- VP behavior: `match` treats VP opcodes as compatible with their base opcode only if base opcode matches, mask is either identical to the root mask or all-ones, and explicit vector length matches the root EVL. `getNode` re-materializes VP nodes by mapping base opcodes back through `ISD::getVPForBaseOpcode(...)`.
- Dependencies/integration: depends on `SelectionDAG`, `TargetLowering`, and VP helpers in `ISD`. This is an adapter layer for code that wants one matching API across scalar/non-VP and VP forms.
- Risks: heavy reliance on `assert` for VP/base-opcode and operand-position invariants; unsupported VP forms with different mask/EVL layouts will fail hard in debug builds. The TODO notes incomplete support for emitting VP intrinsics when mask/vector-length are null or nonstandard.
- Study notes: the key idea is “same combine logic, context-specific legality/matching/building.” Track how `getNumOperands` hides the trailing VP mask/EVL pair from callers.
