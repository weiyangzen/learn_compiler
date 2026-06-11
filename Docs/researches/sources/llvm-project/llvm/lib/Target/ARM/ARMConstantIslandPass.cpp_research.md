# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMConstantIslandPass.cpp

Source group: `group-006474-07abb9bd7deb`
Grouped report: `Docs/researches/groups/group-006474-07abb9bd7deb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMConstantIslandPass.cpp`
Purpose: post-register-allocation `MachineFunctionPass` that fixes ARM/Thumb PC-relative reachability by scattering constant-pool entries and inline jump tables through a function, then iteratively lengthening/shrinking branches and optimizing Thumb2 table branches.

Important symbols/configuration:
- `ARMConstantIslands` owns the pass state: `WaterList`, `CPUsers`, `CPEntries`, `ImmBranches`, `T2JumpTables`, plus subtarget/context pointers (`TII`, `STI`, `AFI`, `DT`, `BBUtils`).
- `CPUser` models one instruction using a constant/jump-table entry, including displacement limits, negative-offset allowance, and `HighWaterMark` to force monotonic movement and convergence.
- `CPEntry` models one materialized pool/jump-table entry plus refcount.
- Hidden CLI knobs materially affect behavior: `arm-adjust-jump-tables`, `arm-constant-island-max-iteration`, `arm-synthesize-thumb-1-tbb`.
- Pass statistics (`NumCPEs`, `NumSplit`, `NumCBrFixed`, `NumTBs`, etc.) expose how much rewriting occurred.

Dependencies:
- Uses ARM target utilities (`ARMBasicBlockUtils`, `ARMFunctionInfo`, `ARMSubtarget`, `ARMBaseInstrInfo`) and machine CFG/layout analyses (`MachineDominatorTree`, `LivePhysRegs`, `MachineConstantPool`, `MachineJumpTableInfo`).
- Relies on precise block size/offset tracking via `BBUtils`; most transformations immediately recompute sizes and offsets.
- TBB/TBH handling depends on inline jump tables and Thumb mode, and is disabled under some hardening modes (`hardenSlsRetBr`, execute-only).

Integration role:
- `runOnMachineFunction` is the orchestration point: renumber blocks, optionally reorder jump-table targets, align non-fallthrough blocks, initially place constants/jump tables, scan function metadata, remove dead entries, then iterate constant-pool relocation and branch fixups until convergence.
- Late optimizations shrink Thumb2 literal loads/branches and turn eligible jump tables into `TBB/TBH`.
- At the end it records cloned constant-pool mappings into `ARMFunctionInfo`, so later stages can relate original and cloned entries.

Risks:
- Convergence is heuristic; the pass hard-fails if constant-pool or branch fixup iterations exceed limits.
- Correctness is layout-sensitive: every split/move/removal must keep CFG, liveness, block numbering, alignment, and offsets synchronized.
- Thumb/ARM differences are everywhere: PC bias, alignment rounding, branch encodings, jump-table alignment, Windows relocation constraints, IT-block splitting hazards.
- Jump-table optimization is conservative; mis-preserving base/index registers or reordering blocks incorrectly would break table dispatch.

Study notes:
- Good entry points are `initializeFunctionInfo`, `handleConstantPoolUser`, `createNewWater`, `fixupConditionalBr`, and `optimizeThumb2JumpTables`.
- The core invariant is “entries start at end of function and only move monotonically earlier,” except reuse of existing in-range clones.
- `WaterList` means “safe insertion points after non-fallthrough blocks”; much of the algorithm is choosing or creating water with minimum padding growth.
