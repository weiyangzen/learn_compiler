# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCTargetMachine.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCTargetMachine.cpp`
Defines the ARC target machine and pass pipeline. It chooses static relocation by default, creates the ELF object-file lowering, allocates target-private machine-function info, and registers backend passes.

Important pipeline:
- `addIRPasses`: atomic expansion before generic IR passes.
- `addInstSelector`: `createARCISelDag`.
- `addPreRegAlloc`: `createARCExpandPseudosPass()` then `createARCOptAddrMode()`.
- `addPreEmitPass`: `createARCBranchFinalizePass()`.

Dependencies:
- Uses `ARCFunctionInfo`, `ARCTTIImpl`, target registration, and LLVM pass-manager interfaces.
- Initialization registers asm printer and DAG isel legacy pass.

Risks / study notes:
- Pre-regalloc order matters: address-mode folding assumes pseudos are already expanded.
- Only one `ARCSubtarget` instance is stored, so this subset does not show per-function subtarget variation.
