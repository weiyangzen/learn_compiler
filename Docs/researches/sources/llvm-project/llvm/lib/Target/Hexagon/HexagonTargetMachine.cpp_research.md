# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetMachine.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetMachine.cpp`
Purpose: Hexagon target-machine implementation, pass registration, machine scheduler construction, per-function subtarget selection, MIR/YAML support, and backend pass-pipeline wiring. Important configuration is extensive hidden `cl::opt` gating for backend passes and behaviors (`rdf-opt`, `rdf-bb-limit`, `disable-hsdr`, `hexagon-cext`, `hexagon-eif`, `hexagon-loop-prefetch`, etc.), plus `createVLIWMachineSched` which builds the custom scheduler with Hexagon mutations.

Dependencies/integration: registers all Hexagon passes in `LLVMInitializeHexagonTarget`, creates `HexagonTargetObjectFile`/`HexagonSubtarget`, hooks PassBuilder callbacks for loop idiom recognition and vector loop-carried reuse, and defines `HexagonPassConfig` methods (`addIRPasses`, `addInstSelector`, `addPreRegAlloc`, `addPostRegAlloc`, `addPreSched2`, `addPreEmitPass`). Risks/study notes: pass ordering is critical here, e.g. `HexagonSplitDoubleRegs` after ISel, RDF after RA, `HexagonSplitConst32AndConst64` before final scheduling, and packetization is mandatory even at `-O0`.
