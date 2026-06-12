# Research: sources/llvm-project/bolt/lib/Passes/RegReAssign.cpp

## Purpose

`RegReAssign.cpp` implements an x86-only optimization that swaps physical registers inside functions to prefer encodings with fewer bytes or better hot-path cost. It can run a conservative callee-saved swap or an aggressive liveness-assisted general-purpose register reassignment.

## Important APIs/Data Structures

- `RegReAssign::runOnFunctions()` is the pass entry point.
- `swap(BinaryFunction &, MCPhysReg A, MCPhysReg B)` rewrites instruction operands and matching CFI register references.
- `rankRegisters()` builds `RegScore` and `RankedRegs` from weighted register appearances, blacklisting unsafe implicit, REX-incompatible, tied, and upper-8-bit cases.
- `conservativePassOverFunction()` tries extended callee-saved registers against classic callee-saved registers such as RBX.
- `aggressivePassOverFunction()` uses `DataflowInfoManager`, liveness, and `RegAnalysis` to find additional profitable swaps.
- `FuncsChanged`, `StaticBytesSaved`, and `DynBytesSaved` track pass results.

## Control Flow

The pass rejects non-x86 binaries. It initializes register bitvectors for classic, callee-saved, and extended register classes. For each simple, non-ignored, non-fragment function, it first attempts the conservative pass. If that fails and `--use-aggr-reg-reassign` is enabled, it runs the aggressive pass.

Ranking counts register use by basic-block execution count while blacklisting unsafe substitutions. The conservative pass looks for a hot extended CSR and a colder classic CSR with a meaningful score gap. The aggressive pass rejects shared or empty fragments, bails when no profitable classic/extended pair exists, computes registers live at entries plus default live-outs and frame pointer aliases, and swaps profitable non-live pairs. `swap()` updates regular operands, CFI register fields, and selected DWARF expression targets.

## Dependencies

The pass depends on x86 target helpers in `MCPlusBuilder`, `MCRegisterInfo`, BOLT CFI mutation APIs, `BinaryFunctionCallGraph`, `RegAnalysis`, `DataflowInfoManager`, liveness analysis, and DWARF expression utilities.

## Integration Points

Register reassignment mutates optimized function bodies before emission. It also touches child fragments of a changed parent function, warns when debug sections are requested because variable `AT_LOCATION` data is not updated, and reports byte-saving estimates to BOLT output.

## Risks

The pass is architecture-specific and exits on non-x86. Debug locations are not updated after register substitutions. Implicit operands, tied operands, upper-8-bit registers, REX restrictions, shared fragments, and live-at-entry registers are all sensitive correctness boundaries. Static and dynamic byte savings are estimates based on register encoding and block execution counts.

## Test/Build Signals

Useful signals include x86 functions using RBX and R12-R15, upper-8-bit registers, instructions that cannot use REX, CFI register operations, split fragments, and `--update-debug-sections`. Runtime output reports either no changes or the number of affected functions plus static and dynamic bytes saved.
