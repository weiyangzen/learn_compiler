# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetLowering.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/include/llvm/CodeGen/TargetLowering.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/CodeGen/TargetLowering.h/chunk-6a49cfa29fdd-00001-of-00002_research.md` |
| 2 | 262144-269647 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/CodeGen/TargetLowering.h/chunk-6a49cfa29fdd-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6a49cfa29fdd-00001-of-00002`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetLowering.h`

This header defines LLVM CodeGen’s target-lowering interface for converting LLVM IR and generic SelectionDAG/GlobalISel operations into target-legal machine-code forms. This chunk covers the beginning and large middle of the file: `MemOp`, `TargetLoweringBase`, and much of `TargetLowering`.

Important symbols and configuration:

- `Sched::Preference` models scheduler policy preferences such as source order, register pressure, ILP, VLIW, fast, or linearized scheduling.
- `MemOp` abstracts fixed-size `memset`, `memcpy`, and `memmove`-like operations, tracking size, destination/source alignment, volatility-derived overlap permission, zero memset, and constant-string memcpy source status.
- `TargetLoweringBase` contains SelectionDAG-independent target properties:
  - legalization enums: `LegalizeAction`, `LegalizeTypeAction`, `AtomicExpansionKind`, `MulExpansionKind`
  - boolean representation via `BooleanContent`
  - select support via `SelectSupportKind`
  - cost/transform hooks for divides, shifts, selects, bit tests, FMA, atomics, memory ops, jump tables, stack guards, address modes, vector operations, complex deinterleaving, libcalls, and GlobalISel localization
  - target configuration setters such as `setOperationAction`, `setLoadExtAction`, `setTruncStoreAction`, `setCondCodeAction`, `addRegisterClass`, `setTargetDAGCombine`, alignment setters, atomic-size setters, and jump-table thresholds
- Legalization state is stored in dense fixed-size tables keyed by `MVT` and ISD opcode:
  - `RegClassForVT`, `NumRegistersForVT`, `RegisterTypeForVT`
  - `TransformToType`, `ValueTypeActions`
  - `OpActions`
  - `LoadExtActions`, `AtomicLoadExtActions`
  - `TruncStoreActions`
  - `IndexedModeActions`
  - `CondCodeActions`
  - sparse maps for promoted operation types and partial-reduce MLA actions
- `TargetLowering` extends `TargetLoweringBase` with SelectionDAG-specific lowering and combine hooks:
  - formal argument, call, return, libcall, tail-call, and inline-asm lowering
  - DAG combine support through `DAGCombinerInfo` and `TargetLoweringOpt`
  - demanded-bits/vector-element simplification hooks
  - known-bits/sign-bits/FP-class hooks for target nodes and GlobalISel instructions
  - expansion helpers for div/rem, multiply, funnel shifts, rotates, fixed-point ops, vector reductions, bit operations, min/max, saturating arithmetic, FP conversions, unaligned memory, vector load/store scalarization, and more

Key dependencies visible in this chunk include LLVM ADT utilities, CodeGen types and DAG classes, machine memory/register classes, IR type/instruction/calling-convention classes, runtime/libcall metadata, alignment and atomic-ordering support, and target interfaces such as `TargetMachine`, `TargetRegisterInfo`, `TargetTransformInfo`, and `MachineFunction`.

Integration role:

This file is a central target ABI/codegen contract. Backend constructors configure `TargetLoweringBase` tables to describe legal types, legal operations, register classes, calling-convention behavior, memory-access legality, atomic lowering strategy, and target-specific combine preferences. Generic lowering, legalization, DAG combining, AtomicExpand, CodeGenPrepare, SelectionDAGBuilder, and GlobalISel query these hooks to decide whether to keep, promote, expand, custom-lower, or libcall operations.

Risks and sharp edges:

- Many hooks default to conservative behavior, but some defaults are intentionally optimistic, such as assuming many operations do not trap or that legal types are desirable.
- Table setters rely on compact bitfield encoding and `MVT`/opcode bounds; incorrect target setup can assert or silently steer legalization incorrectly.
- Several virtual hooks default to `llvm_unreachable`, meaning targets must implement them before selecting corresponding features such as LL/SC atomics, masked atomics, custom jump-table entries, formal argument lowering, calls, returns, split CSR handling, or KCFI.
- Atomic expansion behavior is split across IR-level hooks, SelectionDAG legality tables, extension policies, and fence hooks; mismatched target answers can affect correctness.
- ABI-facing methods for argument breakdown, register counts, extension of returns, byval alignment, stack guards, ptrauth, and inline asm constraints are high-risk because they shape binary interface behavior.
- Pointer/address-space hooks distinguish pointer register type from memory pointer type; targets with non-default address-space behavior need careful overrides.
- The file mixes SelectionDAG and GlobalISel hooks; backend authors must ensure behavior remains consistent where both paths are enabled.

Study notes:

- Start with `LegalizeAction` and `LegalizeTypeAction`; most of the class exists to answer “is this type/op legal, and if not, what should legalization do?”
- The protected configuration methods are intended for target lowering constructors, while public query methods are used by generic CodeGen passes.
- `getValueType` and `getMemValueType` are important for understanding pointer lowering, especially for vectors of pointers and address spaces.
- `CallLoweringInfo`, `ArgListEntry`, and `MakeLibCallOptions` are the main visible data carriers for call/libcall lowering.
- `DAGCombinerInfo` and `TargetLoweringOpt` are the bridge between target-specific combine hooks and generic DAG mutation.
- Memory operation lowering is governed by both thresholds (`MaxStoresPerMemset`, `MaxStoresPerMemcpy`, etc.) and legality/safety hooks (`allowsMemoryAccess`, `getOptimalMemOpType`, `isSafeMemOpType`).
- This chunk ends mid-declaration in the legalization utility section, so later `TargetLowering` APIs and class closing details are not visible here.

### Chunk 2: `chunk-6a49cfa29fdd-00002-of-00002`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetLowering.h`

This chunk is the tail of LLVM CodeGen’s `TargetLowering` interface. It exposes target customization hooks and SelectionDAG helper routines used during instruction selection, DAG legalization/combining, and late machine-instruction emission.

Important visible symbols include `LegalizeSetCCCondCode`, which legalizes `SETCC` / `VP_SETCC` condition codes and reports whether the caller must invert the result; custom instruction hooks `EmitInstrWithCustomInserter` and `AdjustInstrPostInstrSelection`; stack protector hooks `useLoadStackGuardNode` and `emitStackGuardXorFP`; TLS and jump-table lowering helpers; and several DAG transform helpers such as `lowerCmpEqZeroToCtlzSrl`, `expandVectorNaryOpBySplitting`, and `scalarizeExtractedVectorLoad`.

The private methods are mostly compare/div-rem optimization helpers: folding `setcc` with `and` / `or` / binary ops, optimizing signed truncation checks, hoisting masks around logical shifts, folding signed and unsigned remainder equality checks, and expanding unsigned div/rem by constants through decomposition or multiply-high magic.

Dependencies visible in the signatures include core LLVM CodeGen and SelectionDAG types: `SelectionDAG`, `SDValue`, `SDNode`, `EVT`, `SDLoc`, `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `LoadSDNode`, `DAGCombinerInfo`, `CallingConv::ID`, `Type`, `AttributeList`, `DataLayout`, `APInt`, and `SmallVectorImpl`. The final free function `GetReturnInfo` computes lowered return-value `EVT`s and `ISD::OutputArg` flags for a calling convention and return type.

Integration-wise, this header defines extension points that target backends override to customize lowering behavior without changing the generic SelectionDAG pipeline. The hooks bridge target-independent LLVM IR lowering, target-specific legalization, DAG combines, machine instruction insertion, TLS lowering, stack protector lowering, and ABI return lowering.

Risks are mostly semantic-contract risks. `LegalizeSetCCCondCode` requires callers to honor `NeedInvert`; missing that inversion would silently reverse compare results. `EmitInstrWithCustomInserter` can create or modify machine basic blocks, so backend implementations must preserve control-flow correctness. `emitStackGuardXorFP` defaults to `llvm_unreachable`, making it unsafe to call unless the target implements the matching stack-guard behavior. Private DAG folds are likely sensitive to poison/undef, signedness, vector legality, and constant-width edge cases.

Study notes: this chunk is useful for understanding where LLVM target backends plug into SelectionDAG lowering. Focus on the override hooks first, then the helper methods that expose target preferences or canonical lowering patterns. The ABI-facing `GetReturnInfo` declaration marks a boundary between IR type/attribute analysis and backend calling-convention lowering.
