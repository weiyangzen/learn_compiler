# Research: sources/llvm-project/llvm/lib/CodeGen/LiveRegUnits.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveRegUnits.cpp`
- Purpose: bitvector-based live physical register-unit set, similar in spirit to `LivePhysRegs` but tracking regunits rather than register numbers.
- Important symbols/configuration: `removeRegsNotPreserved`, `addRegsInMask`, `stepBackward`, `accumulate`, `addPristines`, `addLiveOuts`, `addLiveIns`.
- Dependencies: `TargetRegisterInfo` regunit/root iteration, `MachineOperand` regmask queries, `MachineFrameInfo` callee-saved data, and block livein/liveout masks.
- Integration role: cheap physical-liveness utility for analyses or transforms that care about register-unit precision and regmask accumulation rather than interval objects.
- Risks: both mask helpers scan all regunits and their roots, so correctness is straightforward but potentially expensive. Pristine/callee-saved logic mirrors `LivePhysRegs`; target metadata quality matters.
- Study notes: contrast `stepBackward` with `accumulate`: one simulates backward dataflow, the other unions all touched/clobbered units.
