# Research: sources/llvm-project/llvm/lib/CodeGen/DetectDeadLanes.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/DetectDeadLanes.cpp`
- Purpose: analyzes subregister lane usage/definition through COPY-like instructions and marks machine operands as dead defs or undef uses when lane-level information proves it.
- Important symbols: `DeadLaneDetector`, `VRegInfo` state (`DefinedLanes`, `UsedLanes`), `lowersToCopies`, `isCrossCopy`, lane transfer helpers (`transferUsedLanes*`, `transferDefinedLanes*`), initialization helpers, `computeSubRegisterLaneBitInfo`, and `DetectDeadLanes::modifySubRegisterOperandStatus`.
- Dependencies: machine SSA virtual-register metadata, target subregister lane-mask composition APIs, COPY-like opcodes (`COPY`, `PHI`, `INSERT_SUBREG`, `REG_SEQUENCE`, `EXTRACT_SUBREG`), pass managers, and debug logging.
- Integration role: this is a correctness pass when subregister liveness is enabled; it exposes hidden dead defs/undef values before later passes like coalescing depend on accurate operand flags.
- The analysis is a bidirectional worklist dataflow over virtual registers defined by COPY-like instructions. It seeds initial lane info from defs/uses, propagates used lanes backwards to sources and defined lanes forwards to copy results, then rewrites operand flags and may rerun if cross-copy undef marking changes the graph.
- Risks: cross-register-class copies are explicitly problematic because lane mappings may be meaningless; the code treats those conservatively and may require extra iterations. PATCHPOINT is special-cased because its declared defs are unreliable.
- Study notes: if `subRegLivenessEnabled()` is false, the pass exits immediately; that guard is central to understanding when this logic matters.
