# Research: sources/llvm-project/clang/lib/AST/ByteCode/ByteCodeEmitter.cpp

Source group: `group-004821-7bc49452a466`
Grouped report: `Docs/researches/groups/group-004821-7bc49452a466_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/ByteCodeEmitter.cpp`
- Purpose: implements bytecode emission/linking for the interpreter, turning analyzed functions into serialized opcodes, relocations, scope metadata, and source maps.
- Important symbols: `ByteCodeEmitter::compileFunc`, `createLocal`, label machinery (`emitLabel`, `getOffset`), generic `emit`/`emitSerialized`, `emitOp`, jump helpers, `speculate`, and generated opcode emitters from `Opcodes.inc`.
- Dependencies/integration: depends on `Context`, `Program`, `Function`, record layout support, lambda capture metadata, `PrimType` classification, and serializable runtime values like `Floating`, `IntegralAP`, and `FixedPoint`.
- Integration role: `compileFunc` is the handoff from AST `FunctionDecl` to interpreter `Function` bytecode, including parameter indexing, lambda capture offsets, validity flags, source mapping, and final code attachment.
- Risks/study notes: only constexpr/MS constexpr functions and lambda static invokers are eligible for full compilation; pointer operands are marshalled as 32-bit native-pointer IDs via `Program`, and jump targets are patched as signed 32-bit offsets, so code size is capped to `unsigned`; if compilation is ineligible or `visitFunc` fails, the function is still marked fully compiled, which callers must interpret carefully.
