# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SelectionDAGInfo.cpp

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SelectionDAGInfo.cpp`
- Purpose: implements AArch64-specific SelectionDAG lowering helpers, mainly for target-node verification and custom lowering of memory/library/tagging operations.
- Important symbols/config:
  - Hidden command-line toggles:
    - `LowerToSMERoutines` (`aarch64-lower-to-sme-routines`, default `true`)
    - `UseMOPS` (`aarch64-use-mops`, default `true`)
  - `verifyTargetNode` allows `AArch64ISD::WrapperLarge` exception and adds `assert`-only structural checks for several vector/predicate target nodes (`CTTZ_ELTS`, `SADDWT/UADDWB`, `SUNPK*`, `TRN/ZIP/UZP`, `RSHRNB_I`).
  - `EmitMOPS`: builds machine nodes for MOPS-based memcpy/memmove/memset pseudos, attaches `MachineMemOperand`s, and handles set-vs-copy return-value shape.
  - `EmitStreamingCompatibleMemLibCall`: rewrites standard libcalls to streaming-compatible variants (`SC_MEMCPY`, `SC_MEMMOVE`, `SC_MEMSET`, `SC_MEMCHR`) when available.
  - `EmitTargetCodeForMemcpy/Memset/Memmove/Memchr`: choose between MOPS, SME-compatible runtime calls, or falling back to default lowering by returning empty `SDValue`.
  - `EmitTargetCodeForSetTag`: lowers MTE tag initialization either as an unrolled sequence (`EmitUnrolledSetTag`) or loop pseudos (`STGloop`/`STZGloop*`) using fixed threshold `kSetTagLoopThreshold = 176`.
- Dependencies/integration:
  - Uses `AArch64MachineFunctionInfo`, `AArch64Subtarget`, `AArch64TargetLowering`, generated `AArch64GenSDNodeInfo.inc`, `MachineMemOperand`, and AArch64 target opcodes/ISD nodes.
  - Integrates with SelectionDAG lowering hooks by overriding memory intrinsic lowering in the target info class.
- Risks:
  - Behavior changes significantly with hidden flags and subtarget features (`hasMOPS`, SME attrs), so debugging codegen may require checking runtime options as well as IR.
  - `EmitTargetCodeForSetTag` assumes size is a compile-time multiple of 16 and asserts that invariant.
  - When custom lowering returns empty `SDValue`, responsibility silently shifts to generic lowering; understanding fallback behavior requires reading callers outside this snippet.
- Study notes:
  - The file is mostly policy routing: MOPS when available, SME-compatible libcalls when needed, else default.
  - The node-verification asserts are valuable for understanding expected operand/result shape of custom AArch64 DAG nodes.
