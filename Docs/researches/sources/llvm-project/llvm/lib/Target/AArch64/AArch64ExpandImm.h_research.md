# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ExpandImm.h

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ExpandImm.h`

Purpose: small interface for AArch64 immediate/address expansion helpers shared by backend code.

Important symbols/configuration:
- `AArch64_IMM::ImmInsnModel { Opcode, Op1, Op2 }`.
- `AArch64_IMM::AddrInsnModel { Opcode }`.
- Declarations for `expandMOVImm` and `expandMOVAddr`.

Dependencies/integration:
- Includes only `SmallVector.h`; intended as a lightweight utility header.
- Consumed by pseudo expansion and likely other backend emitters needing opcode-sequence planning.

Risks:
- The API exposes only low-level opcode/operand tuples, so callers must interpret `Op1`/`Op2` according to opcode correctly.
- No explicit invariants are encoded in the types; correctness is convention-driven.

Study notes:
- Header guard path name reflects placement under `llvm/lib/Target/AArch64/...`, not a public install include path.
- The namespace boundary is `llvm::AArch64_IMM`.
