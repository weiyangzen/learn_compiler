# Research: sources/llvm-project/clang/lib/AST/ByteCode/ByteCodeEmitter.h

Source group: `group-004821-7bc49452a466`
Grouped report: `Docs/researches/groups/group-004821-7bc49452a466_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/ByteCodeEmitter.h`
- Purpose: declares the abstract bytecode emitter interface and shared state used by concrete AST-to-bytecode compilers.
- Important symbols: `ByteCodeEmitter`, `compileFunc`, label/jump helpers, speculative execution helper, local allocation callback `createLocal`, virtual AST visitation hooks (`visitFunc`, `visitExpr`, `visitLValueExpr`, `visitDeclAndReturn`, `visit`, `emitBool`), and generated opcode prototypes from `Opcodes.inc`.
- Dependencies/integration: owns mutable emission state (`Params`, `LambdaCaptures`, `Descriptors`, `LocOverride`, `Code`, `SrcMap`, relocation tables) and references the active `Context` and `Program`.
- Risks/study notes: `compileFunc` has a default `Function *Func = nullptr` in the declaration but the implementation asserts `Func`, so the API shape is looser than the actual contract; stateful members imply one emitter instance is tied to a single ongoing function compilation at a time.
