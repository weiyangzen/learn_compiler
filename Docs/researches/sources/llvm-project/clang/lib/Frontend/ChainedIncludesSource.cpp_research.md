# Research: sources/llvm-project/clang/lib/Frontend/ChainedIncludesSource.cpp

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Frontend/ChainedIncludesSource.cpp`
Purpose: builds in-memory chained PCHs from a list of include files, mainly for testing.

Important symbols/configuration:
- `class ChainedIncludesSource : public ExternalSemaSource` owns the per-include `CompilerInstance`s and forwards memory-usage accounting to nested external AST sources.
- `createASTReader()` loads an in-memory PCH/PCM buffer set into an `ASTReader`, registers built modules in the in-memory module cache, and applies suggested predefines to the preprocessor.
- `createChainedIncludesSource()` iterates `PreprocessorOpts.ChainedIncludes`, clones the invocation per header, strips regular include/macro options, parses each include as `TU_Prefix`, serializes it through `PCHGenerator`, and chains subsequent readers against earlier serialized buffers.
- Final result is a `MultiplexExternalSemaSource` combining the chained source and the final `ASTReader`.

Dependencies:
- Uses `CompilerInstance`, `CompilerInvocation`, `ASTUnit`, `Preprocessor`, `PCHGenerator`, `ASTReader`, `ParseAST`, `InMemoryModuleCache`, `MultiplexExternalSemaSource`, and text diagnostics.

Integration role:
- Supplies an external semantic source backed by chained in-memory PCHs, useful for tests or specialized prefix-header workflows rather than normal production compilation.

Risks:
- Heavy cloning/manual setup of compiler instances makes option drift possible if new relevant invocation fields are added elsewhere.
- Reader creation failure returns `nullptr` without richer recovery.
- Serial buffers are copied repeatedly; comments note a TODO to avoid reallocation.

Study notes:
- The per-include loop is the key algorithm: parse include `i`, serialize to memory, then use it as implicit PCH input for include `i+1`.
- Watch the distinction between the temporary chained compiler instances and the final `OutReader` attached to the caller’s `CompilerInstance`.
