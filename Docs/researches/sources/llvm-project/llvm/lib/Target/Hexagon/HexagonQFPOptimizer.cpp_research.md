# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonQFPOptimizer.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonQFPOptimizer.cpp`
Purpose: post-isel/pre-DCE MachineFunction pass that rewrites HVX floating-point ops to consume qfloat-producing operands directly, replacing IEEE/HF/SF variants with `_mix` or full qfloat variants and then erasing the original arithmetic instruction. Key symbols are `QFPInstMap`, `DisableQFOptimizer`, `DisableQFOptForMul`, and the three helpers `optimizeQfp`, `optimizeQfpOneOp`, `optimizeQfpTwoOp`.

Dependencies/integration: relies on `HexagonSubtarget`, `HexagonInstrInfo`, `MachineRegisterInfo::getVRegDef`, and opcode families such as `V6_vconv_*`, `V6_vadd_*`, `V6_vsub_*`, `V6_vmpy_*`; it only runs when HVX v68+ ops and packetization are enabled, and it preserves liveness by rebuilding instructions with explicit kill-state handling. Risks/study notes: it assumes unique virtual-register defs, explicitly does not handle PHI defs well, has special handling for WR-class producers and non-commutative `vsub`, skips mul by default, and leaves dead conversions for later elimination rather than removing them here.
