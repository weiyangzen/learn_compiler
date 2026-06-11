# Research: sources/llvm-project/llvm/lib/Target/ARM/MLxExpansionPass.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MLxExpansionPass.cpp`
- Purpose: machine-function pass that expands floating-point `VMLA`/`VMLS`-style instructions into separate multiply and add/sub instructions when certain ARM core hazards make the fused form slower.
- Core pass: `MLxExpansion : MachineFunctionPass`, created by `createMLxExpansionPass()`. It inspects VFP/NEON machine instructions late in codegen.
- Important state/heuristics: `ForceExpand`, `ExpandLimit`, `NumExpand`, rolling window `LastMIs[4]`, `IgnoreStall`, and subtarget flags `isLikeA9` / `isSwift`.
- Hazard detection: `getAccDefMI`, `getDefReg`, `hasLoopHazard`, `hasRAWHazard`, and `FindMLxHazard` recognize accumulator chains, RAW stalls, self-loop hazards, and Swift/A9-like pipeline quirks.
- Expansion logic: `ExpandFPMLxInstruction` creates a temp virtual register, emits `VMUL*` then `VADD*`/`VSUB*`, preserves predication/lane operands, and erases the original MLx instruction.
- Dependencies: ARM machine opcode tables/instr info/subtarget info, machine register info, command-line flags, statistics.
- Integration role: microarchitecture-specific peephole/performance pass in the ARM backend, converting semantically equivalent instructions to avoid poor scheduling/retirement behavior.
- Risks: this is heuristic and target-model-specific; over-expansion can regress code size or performance on unaffected cores. It also assumes certain operand layouts for FP MLx instructions and relies on local MBB-only def/use tracing in several helpers.
- Study notes: read `FindMLxHazard` first to understand why expansion happens, then `ExpandFPMLxInstruction` for the exact replacement pattern. The reverse scan with a small MI history is central to the pass design.
