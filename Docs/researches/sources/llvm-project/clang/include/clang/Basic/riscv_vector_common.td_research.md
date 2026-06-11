# Research: sources/llvm-project/clang/include/clang/Basic/riscv_vector_common.td

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/Basic/riscv_vector_common.td`
- Purpose: shared RVV builtin DSL and template library used by `riscv_vector.td`.
- Important symbols/config: `PolicyScheme` (`NonePolicy`, `HasPassthruOperand`, `HasPolicyOperand`), core `RVVBuiltin` record fields (`Suffix`, `Prototype`, `Log2LMUL`, `IntrinsicTypes`, `RequiredFeatures`, `HasFRMRoundModeOp`, `IsTuple`), and the large family of auto-codegen templates like `RVVOutBuiltinSet`, `RVVFloatingBinBuiltinSet`, `RVVWidenBuiltinSet`, reduction/shift/ternary helpers.
- Dependencies: pure TableGen/MLIR-style declarative infrastructure; later C++ generators must understand its type-transformer language and emitted metadata. It references `NAME` heavily, so generated symbol spelling depends on where templates are instantiated.
- Integration role: defines the naming, prototype, intrinsic-type selection, and policy model for all RVV builtin generation. The long leading comment is effectively the specification for the compact suffix/prototype encoding.
- Risks: semantics are encoded in terse transformer strings (`"UvUwzu"`, `"SvvSv"`, etc.); a one-character change can alter ABI, overload set, or intrinsic signature. `Log2LMUL` constraints silently prune illegal types, which can mask coverage gaps.
- Study notes: the most important content is the comment block explaining type transformers and the `RVVBuiltin` fields. Once that model is clear, the rest of the file is mostly reusable pattern libraries.
