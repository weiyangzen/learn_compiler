# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRShiftExpand.cpp

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRShiftExpand.cpp`
- Purpose: IR-level function pass that expands non-constant, non-8/16-bit shifts into explicit loops before type legalization.
- Important symbols: `AVRShiftExpand` pass, `runOnFunction`, and `expand(BinaryOperator*)`. It only rewrites `shl`, `lshr`, `ashr` when the shift amount is variable and the value type is wider than 16 bits.
- Integration role: prevents generic legalization from lowering wide variable shifts into nonexistent AVR libcalls like `__ashlsi3`. This pass complements the SelectionDAG-level constant-shift handling in `AVRISelLowering.cpp`.
- Dependencies: LLVM IR builders and pass registration; declared externally through `createAVRShiftExpandPass()` in `AVR.h` or related infrastructure.
- Risks: it rewrites CFG and inserts PHIs manually, so dominance/branch structure correctness matters. It truncates shift counts to `i8`, which matches AVR lowering expectations but is a target-specific semantic choice.
- Study notes: read this before `LowerShifts` for the full shift story: variable wide shifts are handled in IR, while constant wide shifts are custom-lowered later.
