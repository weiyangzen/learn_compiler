# Research: sources/llvm-project/clang/lib/AST/ByteCode/EvalEmitter.cpp

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/EvalEmitter.cpp`
Purpose: Implements the emitter that executes operations immediately instead of serializing bytecode, reusing `Compiler` lowering.

Important symbols/configuration: `interpretExpr`, `interpretDecl`, `interpretAsPointer`, `interpretAsLValuePointer`, and `interpretCall` are the main entry points; destructor destroys local blocks; `cleanup()` delegates to `InterpState`; label/jump APIs implement predicated execution via `CurrentLabel`/`ActiveLabel`; `createLocal` allocates a local `Block`; `emitRet<PT_Ptr>` contains complex return-value validation and lvalue-to-rvalue conversion logic; `updateGlobalTemporaries` synchronizes lifetime-extended temporaries back to cached `APValue`s.

Dependencies: Uses `Context`, `Program`, `InterpState`, `InterpStack`, `Block`, `Pointer`, `EvaluationResult`, opcode helpers from `Opcodes.inc`, and diagnostic helpers like `CheckFinalLoad`.

Integration role: This is the direct evaluator backend for AST walking. `Compiler<EvalEmitter>` emits into it during `Context::evaluate*` calls.

Risks: Return handling for pointers is subtle: it checks dynamic allocation escape, initialization state, past-end/string-literal cases, constness, and eval-ID ownership. Predicated execution means all emitters must respect `isActive()` or side effects leak across inactive branches.

Study notes: Read `emitRet<PT_Ptr>`, `speculate`, and local block management first; those are where evaluation-specific semantics diverge most from bytecode emission.
