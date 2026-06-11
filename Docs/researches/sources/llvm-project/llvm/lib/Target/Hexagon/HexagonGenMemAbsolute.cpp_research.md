# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenMemAbsolute.cpp

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenMemAbsolute.cpp`
- Purpose: machine pass that folds `CONST32`/`A2_tfrsi` followed by indexed load/store with zero offset into Hexagon absolute-set memory ops.
- Core matching:
  - Base-defining instruction must define a register from an immediate or global.
  - The next use must be a supported indexed load/store using that register as base with offset `0`.
  - The transformed use must dominate all other uses of the base register, and there must be at least 3 uses total.
- Important symbols:
  - `isValidIndexedLoad` and `isValidIndexedStore` map `_io` opcodes to `_ap` absolute-set forms.
  - `HexagonNumLoadAbsConversions` / `HexagonNumStoreAbsConversions` track conversions.
- Dependencies: `HexagonInstrInfo`, `MachineRegisterInfo`, `MachineDominatorTree`, target mem-operand helper APIs (`getBaseAndOffsetPosition`, `getMemOperandWithOffset`).
- Integration role: converts a def-use pair into a more specialized addressing form after machine instruction creation, relying on dominance/use-count rather than IR semantics.
- Risks:
  - Only immediate/global absolute bases are handled.
  - Rejects scalable offsets and nonzero indexed offsets.
  - Store case explicitly avoids `base == source` because the transformed instruction would mix def/use on one register.
  - The “more than 2 uses” profitability rule is simple and may miss profitable small cases.
- Study notes: this is a very local transform; inspect the def/use dominance test and the `RegPos` handling to see the exact load-vs-store operand conventions.
