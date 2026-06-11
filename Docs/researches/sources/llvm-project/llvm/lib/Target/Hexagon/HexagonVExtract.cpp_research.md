# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVExtract.cpp

Source group: `group-006516-71c5acc15916`
Grouped report: `Docs/researches/groups/group-006516-71c5acc15916_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVExtract.cpp`
Implements a `MachineFunctionPass` that replaces repeated `V6_extractw` operations from the same vector register with one vector spill/store plus scalar loads from stack memory.

Purpose and algorithm:
- Collect all `V6_extractw` users grouped by source vector register.
- If occurrences for a vector exceed `VExtractThreshold` (hidden CLI opt, default `1`), materialize the vector to a fresh stack object once, then replace each extract with an address computation plus scalar load.
- This trades multiple extract instructions for one store and multiple loads.

Important symbols/configuration:
- `cl::opt<unsigned> VExtractThreshold("hexagon-vextract-threshold", ...)`
- `genElemLoad`: emits either constant-offset `L2_loadri_io` if extract index is recognized as a compile-time `A2_tfrsi`, or dynamic indexed load via `A2_andir` + `L4_loadri_rr`.
- `EmitAddr` lambda: forms stack addresses using `PS_fia` or `PS_fi`, depending on aligned base register availability.
- Stack alignment base register `AR` comes from `HexagonMachineFunctionInfo::getStackAlignBaseReg()`.

Dependencies/integration:
- Depends on `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonMachineFunctionInfo`, `MachineFrameInfo`, and `MachineRegisterInfo`.
- Allocates non-spill stack objects deliberately to preserve alignment even with variable-sized stack objects.
- Updates alignment requirements by mutating the defining `PS_aligna` if an aligned base register exists.

Behavior details:
- Uses `HRI.getSpillAlign` / `getSpillSize` for vector-reg-class-specific stack layout.
- Chooses store opcode based on register class: `V6_vS32b_ai` for `HvxVRRegClassID`, otherwise `PS_vstorerw_ai`.
- Handles subregister extracts by offsetting base by half the vector size when needed.

Risks/study notes:
- Assumes `MRI.getVRegDef(VecR)` exists and is unique; unsuitable for physical regs or ambiguous defs.
- The constant-index fast path is intentionally narrow: only direct `A2_tfrsi` defs with no subreg on the index register.
- Replacing register extracts with memory traffic may hurt if extracts were cheap or if stack pressure/cache behavior is poor; the threshold governs this tradeoff.
- Alignment-update logic asserts the align base def is `PS_aligna`; broken frame setup would surface here.
