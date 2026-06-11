# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIPreAllocateWWMRegs.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPreAllocateWWMRegs.cpp`
- Purpose: pre-allocates physical VGPRs for defs inside strict WWM/WQM regions, and optionally for SGPR spill-to-VGPR pseudos, to avoid later allocation conflicts for whole-wave semantics.
- Important symbols: `processDef()` chooses a free non-interfering physreg via `RegisterClassInfo` order and `LiveRegMatrix`; `rewriteRegs()` rewrites all operands from virtual to chosen physical registers and reserves them in `SIMachineFunctionInfo`.
- Dependencies: `LiveIntervals`, `LiveRegMatrix`, `VirtRegMap`, `RegisterClassInfo`, `SIMachineFunctionInfo`, CFG traversal via reverse post-order, AMDGPU opcodes `ENTER_STRICT_WWM/WQM`, `EXIT_STRICT_WWM/WQM`, `SI_SPILL_S32_TO_VGPR`.
- Integration role: runs before normal allocation finishes, assigning dedicated VGPRs for sensitive regions and then freezing reserved regs so later allocation avoids them.
- Risks/study notes: `processDef()` assumes a free physreg must exist and calls `llvm_unreachable` otherwise. Rewriting clears subregs by mapping onto physical subregs directly and marks operands non-renamable. The optional flag `amdgpu-prealloc-sgpr-spill-vgprs` widens scope beyond strict-WWM defs.
