# Research: sources/llvm-project/clang/lib/CodeGen/CGCall.h

Source group: `group-004874-a7fe8bc9e513`
Grouped report: `Docs/researches/groups/group-004874-a7fe8bc9e513_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCall.h`
- Purpose: declares the core data structures Clang CodeGen uses to describe callees, call arguments, return slots, and some call-shaping options before lowering a call to LLVM IR.
- `CGCalleeInfo` is the abstract callee descriptor: it carries an optional `FunctionProtoType *` and `GlobalDecl`, letting later code recover prototype/decl context even when the actual callee value is indirect.
- `CGCallee` is the concrete callee carrier. It multiplexes four cases: ordinary function pointer calls, builtins, pseudo-destructors, and virtual calls. The representation is compact but delicate: `KindOrFunctionPointer` stores either a tagged enum or a reinterpreted `llvm::Value*`, with a union for per-kind payload.
- Important ordinary-call state: `OrdinaryInfoStorage` combines `CGCalleeInfo` with `CGPointerAuthInfo`, so pointer authentication metadata travels with indirect calls.
- Important special-call state: `BuiltinInfoStorage` stores builtin ID and decl; `PseudoDestructorInfoStorage` stores `CXXPseudoDestructorExpr`; `VirtualInfoStorage` stores `CallExpr`, method `GlobalDecl`, `this` `Address`, and `llvm::FunctionType *`.
- `CallArg` abstracts one argument as either an `RValue` or an `LValue` needing a copy/load. Its `IsUsed` flag is a one-shot guard against duplicated IR emission; `getRValue` / `copyInto` are meant to consume that state safely.
- `CallArgList` extends `SmallVector<CallArg, 8>` with ABI-specific extras: writebacks, cleanup deactivations, and `StackBase` for `inalloca`/stack-allocated argument memory. `addFrom` merges lists but asserts only one side owns `StackBase`.
- `ReturnValueSlot` models caller-provided return storage plus volatility, “unused”, and “externally destructed” flags. This is how indirect aggregate returns are threaded through call emission without exposing raw IR details.
- `mergeDefaultFunctionDefinitionAttributes` is a utility for reconciling LLVM function attrs with Clang codegen defaults, especially for linked-in bitcode libraries where missing attrs would otherwise pessimize or mis-propagate behavior.
- `FnInfoOpts` is a small flags enum used while arranging `CGFunctionInfo`; visible options are instance method, chain call, and delegate call.
- Integration role: this header is the glue between AST/ABI decisions and later call emission code in `CodeGenFunction`/ABI layers. `CGClass.cpp` uses these abstractions indirectly through constructor/destructor call helpers.
- Risks: the pointer-tagging scheme in `CGCallee` depends on strong invariants about pointer-vs-enum values; `CallArg`’s mutable use tracking is easy to misuse; `inalloca`/writeback handling is ABI-sensitive and non-local.
- Study notes: read `CGCallee` constructors/accessors carefully first, then `CallArg`/`CallArgList`, then match them against constructor/destructor call sites in `CGClass.cpp`.
