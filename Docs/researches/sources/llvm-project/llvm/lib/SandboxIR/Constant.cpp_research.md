# Research: sources/llvm-project/llvm/lib/SandboxIR/Constant.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/Constant.cpp`
- Purpose: implements SandboxIR wrappers/factories for LLVM constants and global-value-like constants, preserving `Context`-owned identity via `getOrCreateConstant()` / `getValue()`.
- Important symbols: `ConstantInt`, `ConstantFP`, `ConstantArray`, `ConstantStruct`, `ConstantVector`, `ConstantAggregateZero`, `ConstantPointerNull`, `UndefValue`, `PoisonValue`, `GlobalVariable`, `GlobalIFunc`, `GlobalAlias`, `NoCFIValue`, `ConstantPtrAuth`, `BlockAddress`, `DSOLocalEquivalent`.
- Dependencies: heavily delegates to LLVM constant factory APIs and type classes; all wrapper recovery goes through `Context`, with mutation tracking through `Ctx.getTracker().emplaceIfTracking<...>()`.
- Integration role: this is the bridge between immutable LLVM constants/global objects and SandboxIR’s cached object graph; it also exposes tracked mutators for globals/aliases so undo/redo machinery can observe ABI-relevant state changes.
- Risks: many paths rely on exact `cast<>` type matches; several accessors use `getValue()` instead of `getOrCreateConstant()`, so callers may need the referenced value to already be materialized in `Context`; global mutators must stay paired with tracker hooks or revert support breaks.
- Study notes: watch the split between type-based constructors (`Type *Ty`) and context-based constructors (`Context &Ctx`), and the explicit `GlobalWithNodeAPI` template instantiations that connect LLVM node iteration APIs back to SandboxIR wrappers.
