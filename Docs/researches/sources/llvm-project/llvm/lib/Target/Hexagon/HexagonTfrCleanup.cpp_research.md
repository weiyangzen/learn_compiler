# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTfrCleanup.cpp

Source group: `group-006516-71c5acc15916`
Grouped report: `Docs/researches/groups/group-006516-71c5acc15916_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTfrCleanup.cpp`
Implements a post-register-allocation `MachineFunctionPass` that cleans up redundant or suboptimal transfer/copy instructions when the copied source is known to be an immediate in the same block.

Purpose and flow:
- Tracks per-basic-block known immediate values in integer registers via `ImmediateMap` (`DenseMap<unsigned, uint64_t>`).
- Rewrites register-register transfers (`A2_tfr`, `A2_tfrp`, `COPY`) into direct constant materialization when the source register’s value is known.
- Removes self-assignments and can replace undef self-copies with `IMPLICIT_DEF`.

Important symbols:
- `HexagonTfrCleanup : MachineFunctionPass`
- `isIntReg`, `setReg`, `getReg`: register classification and 32/64-bit immediate tracking.
- `updateImmMap`: updates or invalidates known immediates after each instruction; clears on calls/regmasks.
- `rewriteIfImm`: builds `A2_tfrsi`, `A2_tfrpi`, `A2_combineii`, or `CONST64` depending on width/value/subtarget.
- `eraseIfRedundant`: removes `Rd = Rd` and conditional transfer equivalents.
- `runOnMachineFunction`: per-block forward scan, optional `SlotIndexes` maintenance.

Dependencies/integration:
- Uses `HexagonInstrInfo`, `TargetRegisterInfo`, `SlotIndexes`, `MachineInstrBuilder`, and Hexagon register classes/subregisters.
- Runs after register allocation; comments explicitly describe emitted machine code patterns it fixes.

Subtarget-specific behavior:
- For 64-bit immediates on TinyCore, `CONST64` generation is disabled because it needs load resources.
- 64-bit register tracking is modeled through `isub_lo`/`isub_hi` subregisters.

Risks/study notes:
- Knowledge is block-local and aggressively cleared on calls/regmasks; profitable cross-block cases are intentionally ignored.
- `rewriteIfImm` assumes copy source/destination width match (`assert`), so incorrect register class formation earlier would trip here.
- The pass preserves slot indices when possible, then repairs changed blocks; index correctness is a key maintenance concern.
- Immediate tracking only recognizes `A2_tfrsi`/`A2_tfrpi` as constant defs; other constant-forming instruction patterns are invisible to this pass.
