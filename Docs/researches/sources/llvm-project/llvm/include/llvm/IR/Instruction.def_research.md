# Research: sources/llvm-project/llvm/include/llvm/IR/Instruction.def

Source group: `group-006203-eebdd3109a4a`
Grouped report: `Docs/researches/groups/group-006203-eebdd3109a4a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Instruction.def`

- Purpose: single opcode registry for LLVM instructions, consumed through repeated macro inclusion to generate enums, helper methods, and typed creation APIs elsewhere.
- Important symbols/configuration:
  - Macro families partition instructions into categories: `TERM`, `UNARY`, `BINARY`, `MEMORY`, `CAST`, `FUNCLETPAD`, `OTHER`.
  - Default macro forwarding lets includers define only the hooks they need, usually via `HANDLE_INST` or category-specific handlers.
  - Numeric opcode assignments are explicit and contiguous within categories:
    - terminators `1..12`
    - unary `13`
    - binary `14..31`
    - memory `32..38`
    - cast `39..52`
    - funclet pad `53..54`
    - other `55..69`
  - Includes notable opcodes such as `CallBr`, `Freeze`, `PtrToAddr`, and `UserOp1`/`UserOp2`.
- Dependencies/configuration implications:
  - No include guard by design; intended for X-macro reuse.
  - Ordering is semantically important for casts; the file explicitly notes `CastInst::isEliminableCastPair` depends on cast opcode order.
- Integration role:
  - `Instruction.h` uses it to build opcode enums and range sentinels like `BinaryOpsBegin`/`End`.
  - `InstrTypes.h` uses it to synthesize per-op constructor helpers such as `CreateFAdd`, `CreateNSWAdd`, etc.
  - Any ABI- or bitcode-relevant consumer that relies on stable opcode numbering indirectly depends on this file’s ordering.
- Risks:
  - Reordering or renumbering breaks category range checks and any logic keyed to opcode ordering.
  - Adding new instructions requires careful placement to preserve category boundaries and any ordering-sensitive algorithms.
- Study notes:
  - This is the canonical map from opcode number to semantic family.
  - The explicit comments are valuable signals for stability constraints, especially around casts and terminators.
