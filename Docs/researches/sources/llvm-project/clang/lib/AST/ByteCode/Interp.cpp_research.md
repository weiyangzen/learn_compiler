# Research: sources/llvm-project/clang/lib/AST/ByteCode/Interp.cpp

Source group: `group-004823-4737522b5237`
Grouped report: `Docs/researches/groups/group-004823-4737522b5237_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Interp.cpp`
Purpose: core implementation of Clang’s constexpr bytecode VM executor. It supplies the runtime legality checks, call/return mechanics, pointer/lifetime logic, dynamic allocation handling, diagnostics, and the final opcode dispatch loop.

Important symbols/configuration:
- `MUSTTAIL` / `USE_TAILCALLS`: platform-gated tailcall dispatch optimization. Disabled for MSVC, PPC, i386, sparc, or missing attribute support.
- Control flow helpers: `Jmp`, `Jt`, `Jf`.
- Diagnostic/check pipeline: `CheckLoad`, `CheckStore`, `CheckFinalLoad`, `CheckConst`, `CheckActive`, `CheckExtern`, `CheckLifetime`, `CheckVolatile`, `CheckDestructor`, `CheckBitCast`, `CheckDynamicMemoryAllocation`, `CheckNewTypeMismatch`.
- Call path: `compileFunction`, `CheckCallable`, `CheckCallDepth`, `Call`, `CallVar`, `CallVirt`, `CallPtr`, `cleanupAfterFunctionCall`.
- Memory/lifetime path: `Free`, `RunDestructors`, `StartThisLifetime`, `EndLifetime`, `MarkDestroyed`, `FinishInitGlobal`.
- Special evaluation path: `BCP` implements speculative execution for `__builtin_constant_p`.
- Dispatch: `InterpFunctions[]`, `Interpret()`, `Opcodes.inc`, `OpReturns()`.

Dependencies:
- Runtime state and IR: `InterpState`, `InterpFrame`, `InterpStack`, `Program`, `Function`, `Pointer`, `Block`, `Descriptor`, `Record`, `CodePtr`, `Opcode`.
- AST/Sema layer: `Expr`, `Decl`, `CXX*` nodes, `ASTContext`, language options, diagnostics IDs.
- Allocation support: `DynamicAllocator`.

Integration role:
- This is the execution engine behind emitted constexpr bytecode. `Compiler<ByteCodeEmitter>` produces functions/opcodes; this file interprets them against `InterpState`, feeds diagnostics back into constant evaluation, and mediates between VM values and Clang AST semantics.

Risks:
- Heavy dependence on subtle invariants: block accessibility, union active-member state, lifetime state, and stack layout must stay synchronized.
- Many behavior branches depend on language version (`C++11/14/20/23/26`, `C23`), so standard-mode regressions are easy to introduce.
- Function-call cleanup is manual and split across normal, variadic, RVO, `this`, and speculative paths.
- Dynamic allocation/deallocation checks are correctness-critical and combine AST provenance checks with runtime block tracking.
- Tailcall and speculative-execution paths are portability-sensitive and harder to debug.

Study notes:
- Read `Interpret()` plus `InterpFunctions[]` first to understand opcode dispatch, then trace representative opcodes into `CheckLoad`/`CheckStore` and `Call`.
- The `Check*` family is effectively the semantic firewall for constexpr legality.
- `BCP` is a distinct execution mode: it suppresses diagnostics, snapshots stack size, and rewrites the result to `int`.
- `FinishInitGlobal` and `copyPrimitiveMemory` matter for AP-int/float/member-pointer storage ownership after global initialization.
