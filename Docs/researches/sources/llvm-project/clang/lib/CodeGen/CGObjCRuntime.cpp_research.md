# Research: sources/llvm-project/clang/lib/CodeGen/CGObjCRuntime.cpp

Source group: `group-004883-6976c1480344`
Grouped report: `Docs/researches/groups/group-004883-6976c1480344_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGObjCRuntime.cpp`
- **Purpose:** Shared implementation for Objective-C runtime codegen helpers used by concrete runtimes. It covers ivar address computation, `@try/@catch/@finally`, `@synchronized`, message-send signature setup, nilability heuristics, callee-destroyed argument cleanup, and ObjC method symbol mangling.
- **Important symbols/configuration:** `ComputeIvarBaseOffset`, `ComputeBitfieldBitOffset`, and `EmitValueForIvarAtOffset` centralize ivar layout access. `EmitTryCatchStmt` builds generic EH control flow around runtime-specific catch entry/exit callbacks. `EmitInitOfCatchParam` applies ARC ownership rules for catch bindings. `getMessageSendInfo` selects either arranged Objective-C method signatures or unprototyped fallback signatures. `canMessageReceiverBeNull` and `canClassObjectBeUnrealized` feed optimization/safety decisions.
- **Dependencies:** Uses `CodeGenModule`, `CodeGenFunction`, AST ObjC decl/stmt nodes, LLVM EH IR constructs (`CatchPadInst`, basic blocks, callee wrappers), ARC helpers, ABI mangling, and Clang record/field layout queries.
- **Integration role:** This file is the non-virtual behavior behind the abstract `CGObjCRuntime` contract. Concrete runtimes supply runtime entry points and metadata emission, while these helpers encode shared IR-generation structure and ownership semantics.
- **Risks:** Bit-field ivar access allocates a fresh `CGBitFieldInfo` per access and comments acknowledge this is wasteful. `canClassObjectBeUnrealized` is a stub that always returns `true`, so any optimization using it is intentionally conservative. Catch/finally emission has several mode-dependent paths (`funclets`, SEH helpers, ARC cleanups), making control-flow correctness sensitive to EH personality and cleanup stack state.
- **Study notes:** The catch path can either receive raw exception values directly from the EH personality or adjust them through `beginCatchFn`. On nil-receiver paths, `destroyCalleeDestroyedArguments` mirrors ownership/destruction obligations that would otherwise be handled by the callee, including `NSConsumedAttr` and record types destroyed in the callee.
