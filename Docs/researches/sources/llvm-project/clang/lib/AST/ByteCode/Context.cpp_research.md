# Research: sources/llvm-project/clang/lib/AST/ByteCode/Context.cpp

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Context.cpp`
Purpose: Implements `Context`, the top-level execution/compilation coordinator for the constexpr VM.

Important symbols/configuration: `isPotentialConstantExpr`, `evaluateAsRValue`, `evaluate`, `evaluateAsInitializer`, `evaluateString`, `evaluateStrlen`, and `tryEvaluateObjectSize` are the public entry points; `classify(QualType)` maps Clang types to `PrimType`; `Run` builds an `InterpFrame` and invokes `Interpret`; `getOrCreateFunction` materializes `Function` metadata including RVO/`this` handling and parameter descriptors.

Dependencies: Uses `Compiler<ByteCodeEmitter>` and `Compiler<EvalEmitter>`, `Program`, `InterpStack`, `InterpFrame`, `Pointer`, `Descriptor`, Clang target info, and AST helpers like `isLambdaCallOperator`.

Integration role: Sits between Clang semantic evaluation requests and the bytecode subsystem. It caches one `Program`, shares an `InterpStack` across evaluations, and knows how to compile function signatures and invoke the interpreter.

Risks: Stack cleanup is manual and highly state-sensitive; several paths call `cleanup()` plus `clearTo()` and rely on recursion checks. `classify()` intentionally collapses many types to `PT_Ptr` or `nullopt`, so downstream code must handle composite/vector/complex/fixed-point cases explicitly. `getOrCreateFunction` rejects partially formed declarations and incomplete lambda metadata.

Study notes: Read `getOrCreateFunction` closely for calling convention details, then `evaluateStringRepr` and `evaluateString` for pointer-based memory inspection patterns used elsewhere.
