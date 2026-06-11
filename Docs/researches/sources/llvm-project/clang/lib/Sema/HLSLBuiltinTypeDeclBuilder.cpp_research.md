# Research: sources/llvm-project/clang/lib/Sema/HLSLBuiltinTypeDeclBuilder.cpp

Source group: `group-004961-08c333253c4a`
Grouped report: `Docs/researches/groups/group-004961-08c333253c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/HLSLBuiltinTypeDeclBuilder.cpp`
- Purpose: programmatic AST builder for HLSL builtin class types, especially resource/buffer/texture/sampler types and their synthetic methods, constructors, fields, templates, and nested helper records.
- Important symbols: `BuiltinTypeDeclBuilder` owns record/template construction; `TemplateParameterListBuilder` creates template params and optional concept constraints; `BuiltinTypeMethodBuilder` incrementally builds methods/ctors/bodies using placeholders like `Handle`, `CounterHandle`, `This`, and `LastStmt`; helpers such as `lookupBuiltinFunction`, `lookupBuiltinType`, `convertParamModifierToParamABI`, and many `add*Method` / `add*Handle*` functions encode specific HLSL surface APIs.
- Dependencies/configuration: tightly coupled to Clang AST node factories (`CXXMethodDecl`, `ParmVarDecl`, `MemberExpr`, `ReturnStmt`, `FunctionTemplateDecl`, etc.), HLSL attrs/resource types (`HLSLAttributedResourceType`, resource class/dimension attrs), builtin function names like `__builtin_hlsl_resource_*`, and `Sema` expression builders for casts/calls.
- Integration role: this is the implementation engine used by the external HLSL sema source to lazily materialize builtin types as real AST declarations. It bridges language surface constructs such as `Texture2D<T>` and `RWBuffer<T>` to internal handle fields plus builtin intrinsics.
- Risks/study notes: behavior is assertion-heavy and assumes specific record layouts (`__handle`, optional `__counter_handle`, `mips` nested records); many methods synthesize AST directly rather than reusing parser paths, so type mismatches or missing builtins become hard failures; overload sets and typed/dependent paths are encoded by convention. Study `BuiltinTypeMethodBuilder::createDecl/finalize`, `addHandleAccessFunction`, and the texture/buffer factory families together.
