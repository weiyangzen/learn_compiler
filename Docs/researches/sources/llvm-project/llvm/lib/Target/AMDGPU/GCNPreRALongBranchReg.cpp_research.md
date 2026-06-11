# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRALongBranchReg.cpp

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRALongBranchReg.cpp`
- Implements a pre-RA estimation pass that reserves one SGPR pair if the function likely contains an unconditional branch whose offset may exceed architectural range after later code growth.
- Hidden option `amdgpu-long-branch-factor` scales how aggressively a branch is considered “long”; `0` disables reservation.
- `generateBlockInfo` approximates each basic block’s size as `8 *` the count of non-meta instructions and then computes block offsets by linear accumulation.
- `run` finds an unused `SGPR_64` register pair via `SIRegisterInfo::findUnusedRegister`, scans last non-debug unconditional branches, estimates branch distance from destination block offset, and if out of range calls `SIMachineFunctionInfo::setLongBranchReservedReg`.
- Integration role: this pass creates headroom for later long-branch expansion when real post-RA size is not yet knowable because spills and other expansions have not happened.
- Risks/study notes: the size model is deliberately rough and only examines unconditional tail branches. It uses destination offset rather than exact source-to-destination delta, so it is a heuristic safety margin, not a precise branch-relaxation analysis.
