# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CodeLayoutOpt.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CodeLayoutOpt.cpp`

Purpose: late `MachineFunctionPass` that aligns specific adjacent AArch64 instruction pairs to improve layout-sensitive execution after scheduling.

Important symbols/configuration:
- `EnableCodeAlignment` CLI bits gate `cmp-csel` and `fcmp-fcsel`.
- `FunctionAlignBytes` CLI opt sets function alignment, validated as power-of-two.
- `isQualifyingIntCompare`, `isFloatingPointCompare`, `isFloatingPointConditionalSelect` define recognized pair heads/tails.
- `alignLayoutSensitivePatterns` finds debug-skipping adjacent pairs and calls `emitP2Align`.
- Stats: `NumFunctionsAligned`, `NumCmpCselPairsDetected`, `NumFcmpFcselPairsDetected`.

Dependencies/integration:
- Uses `AArch64Subtarget` feature queries such as `hasAlignCmpCSelPairs`, `hasFuseCmpCSel`, `hasFuseFCmpFCSel`.
- Works on `MachineBasicBlock`/`MachineInstr`, splitting blocks when alignment must be inserted mid-block.
- Returns `preservesAll`; effect is layout/alignment metadata on blocks/functions, not semantic IR changes.

Risks:
- `emitP2Align` hardcodes `Align(64)` for pair alignment while function alignment uses configurable `FunctionAlignBytes`; pair and function settings can diverge.
- Only matches immediately adjacent pairs with no intervening non-debug instructions, so profitable near-misses are ignored.
- Global `EnableCodeAlignment.addValue(...)` mutation in `runOnMachineFunction` is process-wide CLI state, not per-function local state.

Study notes:
- `optimizeForCodeLayout` first annotates blocks, then raises function alignment only if any pair was found.
- Splitting happens at `prev_nodbg` before the lead instruction so `.p2align` lands at block start.
