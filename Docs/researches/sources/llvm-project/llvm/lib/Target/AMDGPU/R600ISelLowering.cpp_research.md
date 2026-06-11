# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600ISelLowering.cpp

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600ISelLowering.cpp`
- Purpose: main R600 target-lowering implementation for legalized SelectionDAG, covering legality tables, custom lowering, DAG combines, post-isel operand folding, and atomic expansion policy.
- Key configuration in constructor:
  - Binds R600 register classes for scalar/vector 32/64/128-bit types.
  - Marks many loads/stores, extloads, vector element ops, trig, `SELECT_CC`, `FrameIndex`, `GlobalAddress`, `ADDRSPACECAST`, some overflow/bit ops, and intrinsics as `Custom`/`Expand`.
  - Forces `Sched::Source` and registers DAG combines for `FP_ROUND`, `FP_TO_SINT`, vector-elt ops, `SELECT_CC`, `LOAD`.
- Major lowering paths:
  - `EmitInstrWithCustomInserter` expands MIR pseudos such as `FABS_R600`, `FNEG_R600`, `MOV_IMM_*`, `CONST_COPY`, branch pseudos, export/RAT ops, and strips unused LDS return values by converting to no-return variants.
  - `LowerOperation` handles vector element ops, shifts, overflow ops, trig, loads/stores, `BRCOND`, constant-address lowering, `FrameIndex`, addrspace casts, and R600-specific intrinsics such as `r600_tex`, `r600_dot4`, implicit parameter loads, workgroup/workitem IDs, and reciprocal-sqrt ops.
  - Private-memory lowering rewrites sub-dword loads/stores into explicit read-modify-write or extract/extend sequences on 32-bit words.
  - Constant-buffer lowering routes some constant and parameter loads through `CONST_ADDRESS`/`constBufferLoad`.
  - `LowerSELECT_CC` aggressively rewrites compares into native `SET*` or `CND*` instruction shapes, otherwise decomposes unsupported selects into nested supported ones.
  - `PerformDAGCombine` folds patterns to match native instructions better, optimizes swizzles for exports/texture fetches, simplifies `INSERT/EXTRACT_VECTOR_ELT`, and converts parameter-space constant loads to constant-buffer fetches.
  - `FoldOperand`/`PostISelFolding` absorb `FNEG`, `FABS`, literal moves, global-address moves, and constant-buffer copies into native ALU modifier/immediate fields.
- Dependencies: heavy coupling to `AMDGPUISD`, `R600InstrInfo`, `R600FrameLowering`, `R600MachineFunctionInfo`, intrinsic IDs, and TableGen operand naming.
- Integration role: this is the core semantic lowering layer from LLVM IR DAG form into R600-specific DAG/MIR idioms; most backend-specific correctness and code quality funnels through here.
- Risks:
  - Many paths assume 32-bit pointers/register words and special R600 address-space semantics.
  - Private-memory RMW lowering is chain-sensitive and easy to break if vector-scalarization ordering changes.
  - `LowerSELECT_CC` and swizzle optimization are pattern-dense and legality-sensitive; subtle condition-code mistakes would miscompile predicates.
  - Some behavior is explicitly workaround-driven (`FIXME`, dummy chains, special-case `SEXTLOAD` handling).
- Study notes: best read in slices: constructor legality table, custom inserter, `LowerLOAD/STORE`, `LowerSELECT_CC`, then `PerformDAGCombine` and `PostISelFolding`. Cross-reference with `R600Instructions.td` patterns and `R600ExpandSpecialInstrs.cpp`.
