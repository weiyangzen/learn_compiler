# Research: sources/llvm-project/clang/utils/TableGen/ClangOpcodesEmitter.cpp

Source group: `group-006134-d9ffc48234a8`
Grouped report: `Docs/researches/groups/group-006134-d9ffc48234a8_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangOpcodesEmitter.cpp`
- Purpose: Generates the constexpr interpreter opcode machinery from TableGen records: opcode enum names, interpreter dispatch tables, disassembly cases, emitter/evaluator wrappers, and type-based dispatch groups.
- Important symbols: `ClangOpcodesEmitter::run()` iterates `Opcode` records and fans out to `EmitEnum`, `EmitInterpFnList`, `EmitInterpFnDispatchers`, `EmitDisasm`, `EmitEmitter`, `EmitProto`, `EmitGroup`, and `EmitEval`. `Enumerate()` is the central helper: it expands an opcode over cartesian products of type classes and produces suffixed IDs like `FooIntFloat`.
- Dependencies/configuration: Depends on `Opcode` and `Type` records plus per-opcode fields such as `Types`, `Args`, `CanReturn`, `ChangesPC`, `HasCustomLink`, `HasCustomEval`, and `HasGroup`. Generated code assumes interpreter-side symbols like `InterpState`, `CodePtr`, `ReadArg`, `InterpNext`, `ByteCodeEmitter`, and `EvalEmitter`.
- Integration role: This backend keeps the interpreter’s opcode taxonomy, emitters, and runtime dispatch logic synchronized with TableGen definitions instead of hand-maintained switch/enum boilerplate.
- Risks: Type cartesian expansion can grow quickly with broader `Types` lists. `EmitInterpFnDispatchers` has a hardcoded `EndSpeculation` special case, which is a maintenance hotspot if semantics change. `EmitGroup`’s switch generation assumes `NumTypes` accurately reflects the global `PrimType` space when deciding whether to emit a `default` unreachable.
- Study notes: To understand any generated opcode, follow one `Opcode` record through `Enumerate()`: the same expanded identifier is reused consistently across enum generation, dispatch, emitter prototypes, and eval/link implementations.
