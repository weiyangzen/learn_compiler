# Research: sources/llvm-project/llvm/include/llvm/IR/Instructions.h

Source group: `group-006204-ecfde5d126ed`
Grouped report: `Docs/researches/groups/group-006204-ecfde5d126ed_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Instructions.h`
- **Purpose:** Public umbrella header for LLVM IR `Instruction` subclasses. It exposes the concrete C++ API for constructing, querying, mutating, and type-checking most first-class IR instructions visible here: memory ops (`AllocaInst`, `LoadInst`, `StoreInst`, atomics), pointer/indexing (`GetElementPtrInst`), compares, calls, vector/aggregate ops, CFG terminators, EH pads/returns, casts, and `FreezeInst`.

- **Important symbols/configuration:**
  - Many classes store flags in `Instruction` subclass bits via `Bitfield::Element` aliases such as `AlignmentField`, `VolatileField`, `OrderingField`, `CleanupField`, `TailCallKindField`.
  - Memory layout is performance-sensitive: `IntrusiveOperandsAllocMarker`, `HungOffOperandsAllocMarker`, and `IntrusiveOperandsAndDescriptorAllocMarker` control operand storage; `OperandTraits<>` and `DECLARE/DEFINE_TRANSPARENT_OPERAND_ACCESSORS` give fast operand access.
  - Public creation is mostly through `Create(...)` factories or ABI-marked constructors; copying relies on `cloneImpl()`.
  - Several instructions carry extra semantic flags:
    - `AllocaInst`: alignment, `inalloca`, `swifterror`.
    - `LoadInst`/`StoreInst`/`FenceInst`/atomics: volatility, alignment, atomic ordering, sync scope.
    - `GetElementPtrInst`: `GEPNoWrapFlags`, `inbounds`, constant-offset helpers.
    - `ICmpInst`: `SameSign` bit plus predicate transforms.
    - `CallInst`: `TailCallKind`, `ReturnsTwice`, trap detection.
    - `TruncInst`: `nuw`/`nsw`-style wrap bits.
    - FP compare/cast/select/call classes mix in `FastMathFlagsStorage`.
  - `BranchInst` is deprecated in favor of `UncondBrInst` / `CondBrInst`.

- **Dependencies visible in this file:**
  - Core IR types and base classes from `Instruction.h`, `InstrTypes.h`, `DerivedTypes.h`, `Constant.h`, `Use.h`, `User.h`.
  - Control-flow and metadata helpers from `CFG.h`, `ProfDataUtils.h`.
  - Semantic enums/helpers from `CmpPredicate.h`, `AtomicOrdering.h`, `GEPNoWrapFlags.h`, `Intrinsics.h`.
  - ADT/utilities such as `ArrayRef`, `SmallVector`, `MapVector`, `iterator_range`, `Twine`, `std::optional`.
  - The API assumes surrounding LLVM types like `CallBase`, `FuncletPadInst`, `DataLayout`, `KnownBits`, `APInt`, `APFloat`, `SyncScope::ID`, `TypeSize`.

- **Integration role:**
  - This header is central to any LLVM pass or IR builder code that needs concrete instruction APIs rather than generic `Instruction`.
  - Inline query/mutation methods make it a high-traffic dependency for optimizers, analysis passes, frontends, bitcode readers/writers, and codegen.
  - ABI markings (`LLVM_ABI`) show that many behaviors are implemented out-of-line elsewhere, while class layout and many fast-path helpers remain header-visible.
  - Helper free functions at the end (`getPointerOperand`, `getLoadStoreAlignment`, `getAtomicSyncScopeID`, etc.) normalize common pass logic across multiple instruction kinds.

- **Risks / invariants to watch:**
  - Much validation is `assert`-based (`AssertOK`, ordering checks, operand type checks). Invalid construction in release builds can silently create malformed IR.
  - Bitfield packing is dense; sync scope IDs are stored out-of-line in separate members when subclass bits are insufficient. Layout changes are ABI-sensitive.
  - Mutation APIs frequently invalidate iterators or structural assumptions:
    - `PHINode::addIncoming/removeIncomingValue`
    - `SwitchInst::addCase/removeCase`
    - `CatchSwitchInst::addHandler/removeHandler`
    - `IndirectBrInst::addDestination/removeDestination`
  - `ShuffleVectorInst` has many mask classifiers and explicit scalable-vector limitations; some analyses only work for fixed vectors.
  - `CallInst`/`InvokeInst`/`CallBrInst` operand indexing is nontrivial because callee, args, bundles, and CFG successors share one operand array.
  - Exception-handling classes (`LandingPadInst`, `CatchSwitchInst`, `CleanupReturnInst`, etc.) encode structural EH invariants that are easy to violate if edited generically.
  - `SwitchInstProfUpdateWrapper` exists because CFG edits must preserve or drop `MD_prof` branch weights consistently.

- **Study notes:**
  - Read this header by family, not top-to-bottom: memory/atomics, pointer arithmetic, compares, calls, vectors, aggregates, CFG, EH, casts.
  - Pay attention to recurring design patterns: `Create(...)`, `init(...)`, `cloneImpl()`, `classof(...)`, transparent operand accessors, and operand-storage markers.
  - For pass work, the most reusable APIs here are the pointer/load-store helpers, GEP offset helpers, predicate transforms on `ICmpInst`, shuffle mask classifiers, and successor/handler iteration on terminators.
  - The file is also a good map of LLVM IR semantic surface area: instruction flags are usually encoded directly on the instruction object, not in side tables.
