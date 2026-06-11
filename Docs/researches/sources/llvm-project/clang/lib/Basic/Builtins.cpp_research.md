# Research: sources/llvm-project/clang/lib/Basic/Builtins.cpp

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Basic/Builtins.cpp`
Core implementation of Clang builtin metadata access, registration, filtering, and feature checks.

Important symbols:
- `BuiltinInfos`, `BuiltinStrings`, shard machinery, and `Builtin::Context::getShardAndInfo` provide storage/lookup for builtin metadata.
- `initializeBuiltins(...)` registers supported builtins into `IdentifierTable`, then honors `-fno-builtin-*` removals.
- `builtinIsSupported(...)` filters by language/extension mode flags.
- Query helpers parse attribute strings for vector width, printf/scanf-like behavior, nonnull indices, callback encodings, redeclarability, and required target features.
- `shouldGenerateFPMathIntrinsic(...)` encapsulates math builtin lowering policy around errno, optimization, fast-math-like conditions, and target-specific constness.

Dependencies/integration:
- Uses generated `Builtins.inc`/`BuiltinHeaders.def` tables and target-provided builtin shards.
- Interacts with `TargetInfo`, `LangOptions`, `IdentifierTable`, and LLVM triples.

Risks/study notes:
- Much behavior is encoded in compact attribute strings and tablegen-generated data, so bugs can hide in metadata rather than code.
- Aux-target registration is less filtered than normal target registration.
- `shouldGenerateFPMathIntrinsic` is policy-dense and worth reading carefully if math lowering changes.
