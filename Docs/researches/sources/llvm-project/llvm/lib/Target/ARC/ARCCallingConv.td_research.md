# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCCallingConv.td

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCCallingConv.td`
- Purpose: ARC calling convention and callee-saved register description.
- Important symbols:
  - `RetCC_ARC`: returns `i32/i64` in `R0`-`R3`, otherwise spills to 4-byte-aligned stack slots (`8` bytes for `i64`, `4` for `i32`).
  - `CC_ARC`: promotes `i8/i16` to `i32`, passes first integer args in `R0`-`R7`, then spills to stack.
  - `CSR_ARC`: callee-saved set is `R13`-`R25` plus `GP` and `FP`.
- Dependencies and integration:
  - Consumed by ARC lowering/CC assignment generated from TableGen.
- Risks:
  - No visible handling for non-integer/floating/vector types in this excerpt; only the shown integer rules are explicit here.
