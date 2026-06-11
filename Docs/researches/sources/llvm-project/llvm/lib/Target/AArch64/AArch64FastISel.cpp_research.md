# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64FastISel.cpp

Source group: `group-006400-7e2661b186a0`
Grouped report: `Docs/researches/groups/group-006400-7e2661b186a0_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64FastISel.cpp`
- Purpose: target-specific FastISel implementation for AArch64. It provides a fast, mostly O0-oriented lowering path from LLVM IR to machine instructions, with frequent bailouts to SelectionDAG when cases are unsupported or too complex.
- Important symbols:
  - `AArch64FastISel`: main class deriving from `FastISel`.
  - Nested `Address`: models FastISel memory operands with base kind (`RegBase`/`FrameIndexBase`), offset reg, shift/extend mode, immediate offset, and optional `GlobalValue`.
  - Core selection entrypoints: `fastSelectInstruction`, `fastLowerArguments`, `fastLowerCall`, `fastLowerIntrinsicCall`.
  - Addressing helpers: `computeAddress`, `computeCallAddress`, `simplifyAddress`, `addLoadStoreOperands`.
  - Instruction emitters: `emitAddSub*`, `emitLogicalOp*`, `emitLoad`, `emitStore`, `emitIntExt`, shift helpers, compare/branch helpers.
  - Optimization helpers: `isIntExtFree`, `isMulPowOf2`, `optimizeIntExtLoad`, `foldXALUIntrinsic`, `optimizeSelect`.
- Dependencies and configuration:
  - Uses AArch64 target metadata heavily: `AArch64Subtarget`, `AArch64RegisterInfo`, `AArch64CallingConvention`, `AArch64FunctionInfo`, `AArch64AddressingModes`, generated `AArch64GenFastISel.inc`.
  - Depends on generic CodeGen infrastructure: `FastISel`, `FunctionLoweringInfo`, `MachineInstrBuilder`, `MachineMemOperand`, `CCState`, `LibcallLoweringInfo`.
  - Many target gates are explicit: no SME state in `createFastISel`, numerous bailouts for ILP32, varargs, unsupported address spaces, big-endian vector cases, Windows Arm64EC, special calling-convention features, authenticated indirect branches, some atomics, and large-model ELF calls.
- Integration role:
  - `AArch64::createFastISel(...)` returns this selector when the function/subtarget is compatible.
  - Fast path covers integer/fp arithmetic, loads/stores, branches, compares, selects, calls/returns, small memcpy lowering, many scalar intrinsics, and some overflow/cmpxchg lowering.
  - When it cannot guarantee correctness or lacks coverage, it intentionally returns `false` so the generic/SelectionDAG pipeline takes over.
- Risks:
  - The file is table-heavy and hand-encoded; opcode selection, reg-class constraints, and addressing-mode legality are easy places for drift bugs.
  - Address folding is subtle: `computeAddress` and `simplifyAddress` mix IR pattern matching with AArch64 encoding restrictions, so regressions can appear as missed folds or wrong offsets.
  - Load/extend coalescing (`selectLoad`, `selectIntExt`, `optimizeIntExtLoad`) mutates/deletes already emitted code; that path is correctness-sensitive.
  - Call lowering is intentionally narrow; unsupported ABI details often fail late unless guarded carefully.
  - Several comments note duplicated logic or FIXME coverage gaps, especially around globals, large code model, custom args, and memmove/memcpy behavior.
- Study notes:
  - Best reading order: `fastSelectInstruction` dispatch, then `Address`/`computeAddress`, then `emitLoad`/`emitStore`, then arithmetic emitters, then call/intrinsic lowering.
  - A recurring pattern is “try to fold IR structure into one AArch64 instruction; otherwise materialize/registerize and fall back”.
  - `foldXALUIntrinsic` and overflow intrinsic lowering are good examples of FastISel exploiting condition flags to avoid extra compares.
