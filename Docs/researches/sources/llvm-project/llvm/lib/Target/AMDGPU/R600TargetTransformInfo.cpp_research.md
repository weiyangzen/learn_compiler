# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetTransformInfo.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetTransformInfo.cpp`
Purpose: R600-specific TTI implementation for register counts, vector widths, vectorization legality, unrolling, and selected instruction costs. Important symbols: `getHardwareNumberOfRegisters`, `getLoadStoreVecRegBitWidth` keyed by AMDGPU address spaces, `isLegalToVectorizeMemChain`, `getMaxInterleaveFactor`, `getCFInstrCost`, and cheap `ExtractElement`/`InsertElement` costing for 32-bit+ element vectors. Integration/risk: feeds mid-level optimization decisions before codegen; several answers are deliberately approximate (`4 * 128` registers, scalar register width reported as 32), and unsupported address spaces hit `llvm_unreachable`.
