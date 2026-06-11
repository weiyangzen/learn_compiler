# Research: sources/llvm-project/clang/lib/CodeGen/CGCleanup.cpp

Source group: `group-004874-a7fe8bc9e513`
Grouped report: `Docs/researches/groups/group-004874-a7fe8bc9e513_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCleanup.cpp`
- Purpose: implements the runtime bookkeeping and LLVM IR emission for cleanup scopes, including normal-path cleanups, EH-path cleanups, branch threading through cleanups, activation/deactivation flags, and Windows SEH async-scope markers.
- `DominatingValue<RValue>` helpers save/restore `RValue` state across cleanup emission boundaries. They distinguish scalar, complex, and aggregate cases and decide whether values must be materialized into memory to remain dominating.
- `EHScopeStack::allocate` / `deallocate` manage a manually grown backwards buffer for heterogeneous scope objects. This is low-level storage infrastructure used by cleanup/catch/filter/terminate scopes defined in `CGCleanup.h`.
- Stack queries like `containsOnlyNoopCleanups`, `requiresLandingPad`, and `getInnermostActiveNormalCleanup` support higher-level codegen decisions about whether control flow must thread through cleanup logic.
- `pushCleanup`, `popCleanup`, `pushFilter`, `pushCatch`, `pushTerminate`, and `popNullFixups` implement the mutable exception-scope stack. `pushCleanup` also suppresses EH cleanups under a terminate scope and emits `llvm.seh.scope.begin` for relevant MSVC `-EHa` cases.
- Branch-fixup machinery is central: `ResolveAllBranchFixups`, `TransitionToCleanupSwitch`, `ResolveBranchFixups`, and `EmitBranchThroughCleanup` allow forward branches/gotos/returns to cross scopes that may later materialize cleanup blocks, using a destination slot plus switch-based dispatch when needed.
- `PopCleanupBlocks` and especially `PopCleanupBlock` are the heart of cleanup lowering. They decide whether a cleanup needs normal and/or EH code, emit direct fallthrough cleanups when possible, otherwise synthesize cleanup entry/exit blocks, route branch-through and branch-after control flow, and simplify entry blocks afterward.
- `EmitCleanup` handles conditional cleanups via active flags, creating `cleanup.action` / `cleanup.done` blocks and delegating actual cleanup logic to the stored `EHScopeStack::Cleanup` object.
- Activation control (`createCleanupActiveFlag`, `initFullExprCleanupWithFlag`, `SetupCleanupBlockActivation`, `ActivateCleanupBlock`, `DeactivateCleanupBlock`) supports cleanups whose execution is conditional or whose lifetime spans different CFG regions.
- `getNormalCleanupDestSlot` provides the `i32` alloca used as a branch discriminator for threaded cleanup exits.
- `EmitCXXTemporary` integrates cleanup machinery with C++ temporary destruction by pushing a destroy cleanup for nontrivial objects.
- Windows async EH support is explicit: `EmitSehScope`, `EmitSehCppScopeBegin/End`, and `EmitSehTryScopeBegin/End` wrap cleanup transitions with runtime intrinsics when `EHAsynch` is enabled.
- Dependencies visible here: `CGCleanup.h` data structures, `CodeGenFunction`, LLVM IR blocks/instructions, and the `EHScopeStack` API. This file is heavily used by constructor/destructor cleanup logic in `CGClass.cpp`.
- Integration role: this is the control-flow substrate beneath C++ object lifetime code. `CGClass.cpp` pushes many custom cleanup objects onto this stack; this file decides how and when those cleanups become actual IR.
- Risks: manual arena storage plus explicit destruction is error-prone; branch fixup state is subtle and can miscompile nonlocal control flow if scope depths or destination indices drift; cleanup activation flags interact delicately with dominance and conditional branches.
- Study notes: read `EmitBranchThroughCleanup` and `PopCleanupBlock` together; they explain most of the non-obvious CFG behavior. Then trace how `ActivateCleanupBlock`/`DeactivateCleanupBlock` introduce active flags.
