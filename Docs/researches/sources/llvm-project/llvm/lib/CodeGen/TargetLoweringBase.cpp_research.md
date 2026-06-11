# Research: sources/llvm-project/llvm/lib/CodeGen/TargetLoweringBase.cpp

Source group: `group-006314-73257db452f1`
Grouped report: `Docs/researches/groups/group-006314-73257db452f1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetLoweringBase.cpp`
Implements the shared, target-independent base of `llvm::TargetLowering`. This file establishes legalization defaults, runtime-libcall mappings, register/type property computation, jump-table and memory-access heuristics, stack protector/safestack hooks, reciprocal-estimate parsing, and several SelectionDAG/GlobalISel support utilities.

Important symbols and configuration:
- Hidden CLI knobs: `jump-is-expensive`, `min-jump-table-entries`, `max-jump-table-size`, `jump-table-density`, `optsize-jump-table-density`, `min-bit-test-cmps`, `max-store-memset`, `max-store-memcpy`, `max-store-memmove`, `disable-strictnode-mutation`.
- Large `RTLIB` mapping layer converts EVTs/MVTs and atomic op properties into concrete runtime libcalls: shifts/div/rem, FP conversions, transcendentals, vector libcalls, outlined atomics, sync builtins, unordered-atomic memset/memcpy/memmove.
- Constructor and `initActions()` establish global legalization defaults: many ISD ops default to `Expand`, select operations default to `LibCall` or `Promote`, illegal tiny integers (`i2`, `i4`) are pre-marked for expansion, strict FP mutation is controlled here.
- Type/register legalization core: `getTypeConversion`, `computeRegisterProperties`, `getVectorTypeBreakdown{,MVT}`, `findRepresentativeClass`, `getShiftAmountTy`, `getSetCCResultType`.
- Lowering/runtime helpers: `emitPatchPoint`, `GetReturnInfo`, stack guard/safestack accessors, memory-access checks, switch/jump-table heuristics, reciprocal estimate parsing, MMO flag builders, and `shouldLocalize` for GlobalISel rematerialization/localization.

Dependencies and integration role:
- Sits at the boundary between IR/SelectionDAG/GlobalISel and target-specific lowering. It depends on `ISD` opcodes, `EVT`/`MVT`/`LLT`, `Machine*` classes, `RuntimeLibcallInfo`, `TargetMachine`, `TargetRegisterInfo`, `DataLayout`, IR attributes/types, atomics, and profile/size heuristics.
- Provides the baseline policy every backend starts from before adding target-specific legality, calling convention, addressing-mode, and libcall overrides.
- Feeds multiple subsystems: DAG legalization, SelectionDAGBuilder, TTI switch lowering heuristics, stackmaps/statepoints, stack protector insertion, safe stack lowering, memory-op formation, and GlobalISel placement heuristics.

Risks and sharp edges:
- This file encodes many global defaults; missing target overrides may produce correct but poor code, or accidentally route expensive operations through libcalls/expansions.
- Type legalization paths are intricate, especially for vectors, scalable vectors, soft-float modes, and promoted half/bfloat16. Small changes can cascade through register counts and calling convention lowering.
- `emitPatchPoint` and libcall/stackmap handling rely on operand conventions and MMO construction details; mistakes here affect GC/statepoint correctness and binary interfaces.
- Reciprocal estimate parsing is string-based and fatal on malformed refinement syntax.
- Addressing mode legality and misaligned access checks are deliberately conservative defaults, so target performance heavily depends on overriding them appropriately.

Study notes:
- `initActions()` and `computeRegisterProperties()` are the best entry points for understanding default legalization policy and how targets refine it.
- The `RTLIB` helpers are effectively ABI/runtime contracts: they map IR-level unsupported ops to compiler-rt/libgcc entry points and outlined atomic helpers.
- For backend work, pay special attention to the interaction between type legalization (`getTypeConversion`), register decomposition (`getVectorTypeBreakdown`), and memory legality (`allowsMemoryAccess*`), because those shape nearly every downstream lowering decision.
