# Research: sources/llvm-project/clang/include/clang/Sema/SemaHLSL.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaHLSL.h`
- Purpose: major HLSL semantic-analysis module covering buffers, shader entry attributes, root signatures, resource typing/binding, semantic annotations, ABI compatibility, and HLSL-specific conversions.
- Important symbols: `CreateHLSLAttributedResourceType`, `DeclBindingInfo`, `ResourceBindings`, many `merge*Attr`/`handle*Attr` methods, `CheckEntryPoint`, `CheckBuiltinFunctionCall`, resource conversion helpers, root-signature APIs, semantic flattening structs, and implicit binding sequencing.
- Dependencies: extensive AST attr/type infrastructure, `llvm::dxil::ResourceClass`, HLSL root-signature types, `DenseMap`, `SmallVector`, `StringSet`, and `Triple::EnvironmentType`.
- Integration role: this is both a declaration-attribute processor and a shader semantic validator; it tracks global/local resource bindings and stage/semantic correctness across the whole translation unit.
- Risks/study notes: this class owns significant mutable state (`Bindings`, `Assigns`, `DefaultCBufferDecls`, unpopulated type locs, semantic contexts), so ordering of semantic actions matters; resource binding inference and semantic flattening look like the highest-complexity areas.
