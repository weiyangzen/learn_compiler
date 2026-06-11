# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp/chunk-435d67444427-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp/chunk-435d67444427-00002-of-00003_research.md` |
| 3 | 524288-524880 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp/chunk-435d67444427-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-435d67444427-00001-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp`

**Purpose:** Implements LLVM IR to SelectionDAG lowering for the visible front half of `SelectionDAGBuilder`. This chunk covers value/register part splitting and joining, debug info lowering, branch/switch/jump-table/bit-test lowering, EH-related terminators, stack protector DAG generation, ordinary and atomic memory operations, target intrinsic lowering, vector shuffles, casts, GEPs, and selected math intrinsic expansion.

**Important symbols/configuration:**
- `LimitFloatPrecision` / `-limit-float-precision`: enables approximate inline `f32` expansions for `exp`, `exp2`, `log`, `log2`, `log10`, and `pow(10.0f, x)`.
- `InsertAssertAlign` / `-insert-assert-align`: controls insertion of experimental `assertalign` nodes for aligned intrinsic returns.
- `SwitchPeelThreshold`: hidden switch lowering probability threshold.
- `MaxParallelChains = 64`: caps DAG chain fanout for large aggregate loads/stores.
- `getCopyFromParts`, `getCopyToParts`, vector variants, and `widenVectorToPartType`: central ABI/register-part assembly and disassembly helpers.
- `RegsForValue`: describes how LLVM values occupy virtual/physical registers and emits `CopyFromReg`, `CopyToReg`, and inline-asm register operands.
- `SelectionDAGBuilder::{visit,getValue,setValue-related flow}`: dispatches IR opcodes to DAG lowering and manages `NodeMap`, roots, pending chains, exports, and debug info.
- `visitLoad`, `visitStore`, `visitAtomic*`, `visitMasked*`, `visitFence`: memory lowering paths.
- `visitCondBr`, `FindMergedConditions`, `visitSwitchCase`, `visitJumpTable*`, `visitBitTest*`: control-flow lowering helpers.
- `visitTargetIntrinsic`, `getTargetIntrinsicOperands`, `handleTargetIntrinsicRet`: target intrinsic lowering path.

**Dependencies:** This file is deeply integrated with LLVM CodeGen and IR APIs: `SelectionDAG`, `TargetLowering`, `MachineFunction`, `MachineBasicBlock`, `MachineFrameInfo`, `MachineMemOperand`, `FunctionLoweringInfo`, `BranchProbabilityInfo`, `TargetTransformInfo`, `DebugInfoMetadata`, EH personality utilities, and target-specific intrinsics for AArch64/AMDGPU/WebAssembly. It also depends on alias analysis, value tracking, constant folding/ranges, and target library information for memory and intrinsic decisions.

**Integration role:** This is a core bridge between canonical LLVM IR and target-aware SelectionDAG nodes. It translates high-level IR semantics, attributes, metadata, calling convention details, debug locations, exception handling structure, and memory ordering into DAG nodes suitable for legalization, combining, instruction selection, and machine CFG construction.

**Risks / sharp edges:**
- ABI part splitting/joining is highly sensitive to endian ordering, vector/scalable-vector handling, calling convention register breakdown, and soft-fp/integer container mismatches.
- Chain management is subtle: volatile/atomic operations use `getRoot()`, ordinary loads may be deferred in `PendingLoads`, and constrained FP has separate pending strict/non-strict queues.
- Debug info lowering has many fallback paths: dangling values, argument debug values, frame-index values, multi-register fragments, poison kill locations, and salvage attempts.
- Branch condition merging trades code shape against dependency cost and branch predictability; mistakes can affect both performance and CFG probabilities.
- Memory lowering must preserve alignment, AA metadata, range metadata, invariant/nontemporal flags, atomic ordering, sync scope, and address-space pointer representation.
- Approximate math expansion is controlled by a hidden global precision limit and intentionally emits polynomial approximations with limited accuracy.
- The chunk ends mid-function at `FindPreallocatedCall`, so preallocated-call lowering behavior is not visible here.

**Study notes:**
- Start with `getValue()` / `getValueImpl()` to understand how constants, arguments, allocas, metadata, basic blocks, and deferred instructions become `SDValue`s.
- Then study `visit()` and root helpers (`getRoot`, `getMemoryRoot`, `getControlRoot`) because most lowering correctness depends on chain discipline.
- `RegsForValue` plus `getCopyToParts` / `getCopyFromParts` explain how legal register values represent arbitrary IR types.
- For control flow, read `visitCondBr` through `visitSwitchCase` together; switch/jump-table/bit-test lowering stores work in `SL`.
- For memory, compare `visitLoad`/`visitStore` with `visitAtomicLoad`/`visitAtomicStore` to see how relaxed DAG scheduling changes once ordering is required.
- For target hooks, `TargetLowering` is the main extension point: register breakdown, intrinsic memory info, stack protector hooks, volatile/atomic preparation, vector gather/scatter legality, and return lowering all delegate target-specific behavior.

### Chunk 2: `chunk-435d67444427-00002-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp`

Partial chunk of LLVM SelectionDAG lowering code. This section is a dense part of the IR-to-SelectionDAG bridge: it lowers LLVM intrinsics, ordinary calls, libc/libm call optimizations, inline asm, argument lowering, switch lowering, vector operations, stackmaps, patchpoints, EH invoke ranges, and VP/constrained FP operations into `ISD::*` DAG nodes plus target hooks.

**Purpose**

The visible code converts high-level LLVM IR constructs into SelectionDAG nodes and call-lowering metadata. It coordinates value mapping via `setValue`, memory/control chain management via `DAG.setRoot`, pending load/export chains, and target-specific lowering through `TargetLowering`, `SelectionDAGTargetInfo`, and `MachineFunction` state.

**Important Symbols And Flows**

- `SelectionDAGBuilder::visitIntrinsicCall` is the main intrinsic dispatcher. It maps many LLVM intrinsics to `ISD::*` nodes, target intrinsic fallback, helper visitors, or diagnostics.
- Memory intrinsics use `DAG.getMemcpy`, `getMemset`, `getMemmove`, atomic variants, `MachinePointerInfo`, `AAMDNodes`, alignment, volatility, and `BatchAA`.
- FP intrinsics lower to direct nodes, expansion helpers like `expandLog`, constrained FP strict nodes, FP environment nodes, and fast-math-aware forms.
- Vector and VP paths include `visitVectorPredicationIntrinsic`, `visitVPLoad`, `visitVPStore`, `visitVPGather`, `visitVPScatter`, strided VP loads/stores, reductions, interleave/deinterleave, splice, reverse, histograms, extract-last-active, and active-lane masks.
- Call lowering is centered on `LowerCallTo`, `lowerInvokable`, `TargetLowering::LowerCallTo`, and `populateCallLoweringInfo`.
- Tail-call state is tracked with `HasTailCall`; tail calls may return a null chain from lowering.
- EH invoke ranges are bracketed by `lowerStartEH` and `lowerEndEH`, using `MCSymbol` labels and `MachineFunction` EH metadata.
- Inline asm handling is decomposed into constraint parsing/selection, register assignment, memory operand preparation, `ISD::INLINEASM` / `ISD::INLINEASM_BR` emission, output copy-back, and diagnostics.
- Argument lowering is handled by `SelectionDAGISel::LowerArguments`, including ABI flags, sret demotion, Swift attributes, byval/byref/inalloca/preallocated handling, copy elision candidates, debug frame-index repair, and entry-code hooks.
- Switch lowering uses case clustering, jump tables, bit tests, binary splitting, probability scaling, and dominant-case peeling.

**Dependencies And Integration Points**

This code depends heavily on LLVM CodeGen infrastructure: `SelectionDAG`, `TargetLowering`, `SelectionDAGTargetInfo`, `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `BranchProbabilityInfo`, `LibFunc`, `InlineAsm`, and IR classes like `CallInst`, `CallBase`, `InvokeInst`, `VPIntrinsic`, `ConstrainedFPIntrinsic`, `AllocaInst`, and `Argument`.

Target integration is explicit. Targets influence legality, register classes, calling convention lowering, inline asm constraints, stack guard lowering, vector predicate memory flags, gather/scatter index extension, FP environment support, libc call custom emission, and switch lowering support structures.

**Configuration And ABI-Relevant Behavior**

The chunk is ABI-sensitive. It constructs `ISD::InputArg` and `ISD::OutputArg` records with flags for `sret`, `zext`, `sext`, `inreg`, `byval`, `byref`, `inalloca`, `preallocated`, `swiftself`, `swifterror`, `swiftasync`, `nest`, `returned`, pointer address spaces, memory alignment, split arguments, and consecutive-register requirements.

Optimization level affects behavior: lifetime intrinsics are discarded at `-O0`, switch peeling/splitting is disabled in some low-opt or min-size cases, and argument copy elision is designed to help common entry-block copies.

Target options affect FP fusion (`AllowFPOpFusion`), FastISel argument handling, branch target enforcement range-check suppression, tail-call eligibility, and strict FP handling.

**Risks And Fragile Areas**

- Chain management is subtle. Incorrect use of `getRoot`, `getMemoryRoot`, `getControlRoot`, `PendingLoads`, or `PendingConstrainedFP` can reorder memory, EH, FP environment, or call side effects incorrectly.
- Tail-call lowering uses null `SDValue` chains as a sentinel. Helpers must preserve `HasTailCall` and avoid emitting continuation code.
- Inline asm constraint handling is error-prone: mismatched tied operands, indirect register inputs, reserved physical registers, address-vs-memory constraints, and PIC function operands all have special cases.
- ABI flags must match frontend attributes and target CC lowering. Mis-set `ByVal`, `Preallocated`, `InAlloca`, or alignment flags can produce wrong stack layout or cleanup behavior.
- Vector predicate lowering assumes EVL zero-extension to `TLI.getVPExplicitVectorLengthTy`; mismatches can affect scalable/vector targets.
- Some optimizations depend on alias analysis (`BatchAA`) and constant memory detection. Wrong chain choice could miscompile memory ordering.
- Argument copy elision mutates frame-index mapping and debug info; failures must leave original stack objects and stores intact.
- Switch probability scaling and jump-table default handling are sensitive to unreachable defaults and security attributes like branch target enforcement.

**Study Notes**

This chunk is useful for understanding how LLVM’s SelectionDAG path preserves IR semantics while exposing target-specific lowering hooks. The main pattern is: convert IR operands with `getValue`, derive target value types with `TargetLowering`, create DAG nodes, record results with `setValue`, and update memory/control roots when side effects occur.

For debugging codegen issues in this area, trace three things together: the selected intrinsic/call path, the chain used for ordering, and the ABI/value-type flags passed into target lowering. For inline asm and calls, also inspect register assignment and operand bundle handling because those directly affect machine instruction shape.

### Chunk 3: `chunk-435d67444427-00003-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp`

Partial chunk from `SelectionDAGBuilder.cpp`, showing the tail of logic that gathers lowered output values and records them for an instruction `I`.

Purpose:
- Builds a SelectionDAG value for an LLVM IR instruction by collecting per-output lowered values into `ResultValues` and their corresponding value types into `ResultVTs`.
- Finalizes the result with an `ISD::MERGE_VALUES` DAG node and stores it via `setValue(&I, V)`.

Important symbols:
- `TargetLowering::C_Other`: constraint kind handled by calling target-specific lowering.
- `TLI.LowerAsmOutputForConstraint(...)`: target hook used to lower an asm output constraint.
- `Chain`, `Flag`: DAG sequencing/control operands used during lowering.
- `OpInfo`: carries constraint metadata, including `ConstraintVT`.
- `InitialDef`: incremented after lowering a `C_Other` output.
- `ResultValues`: collected `SDValue`s for the final merged node.
- `ResultVTs`: collected result value types.
- `DAG.getNode(ISD::MERGE_VALUES, ...)`: creates a multi-result DAG node.
- `setValue(&I, V)`: binds the lowered DAG value back to the source IR instruction.

Dependencies:
- Depends on `TargetLowering` for constraint classification and target-specific lowering.
- Depends on SelectionDAG APIs: `SDValue`, `DAG.getNode`, `DAG.getVTList`, `ISD::MERGE_VALUES`, and `getCurSDLoc()`.
- Uses the current DAG chain and optional flag to preserve ordering/side-effect relationships.

Integration role:
- This appears to be part of lowering inline assembly outputs or similarly constrained outputs into SelectionDAG form.
- It bridges target-specific constraint lowering with the generic SelectionDAG value map by merging all output values into a single DAG result associated with instruction `I`.

Risks:
- `ResultValues` and `ResultVTs` must stay aligned; mismatches would create invalid multi-result DAG construction.
- `OpInfo.ConstraintVT` must correctly describe the lowered `SDValue`; incorrect typing can cause later DAG verification or instruction selection failures.
- The default case silently does nothing, so unsupported or unexpected constraint kinds may produce missing results unless handled earlier.
- `InitialDef` mutation is visible but not contextualized in this chunk; incorrect accounting could affect mapping between asm defs and lowered outputs.

Study notes:
- Focus on how constraint kinds map to result values and value types before the final `MERGE_VALUES`.
- `C_Other` is delegated to target lowering, making this path important for target-specific ABI or register constraint behavior.
- The final `setValue(&I, V)` is the key integration point with the broader SelectionDAGBuilder value tracking.
