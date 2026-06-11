# Research: sources/llvm-project/clang/utils/TableGen/ClangBuiltinTemplatesEmitter.cpp

Source group: `group-006133-8579e23628b2`
Grouped report: `Docs/researches/groups/group-006133-8579e23628b2_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangBuiltinTemplatesEmitter.cpp`
- Purpose: emits builtin-template metadata, either as an X-macro list of builtin template names or as code constructing `TemplateParameterList` objects for a builtin-template kind switch.
- Important symbols:
  - Global accumulators `TemplateNameList`, `CreateBuiltinTemplateParameterList`, `BuiltinClasses`.
  - `ParserState` tracks nesting depth, unique temp names, and one-time emission of builtin type infos (`size_t`, `uint32_t`).
  - `ParseTemplateParameterList()` recursively lowers TableGen template args into C++ statements creating `TemplateTypeParmDecl`, `TemplateTemplateParmDecl`, and `NonTypeTemplateParmDecl`.
  - `EmitCreateBuiltinTemplateParameterList()` and `EmitBuiltinTemplate()` append switch cases and X-macro entries.
- Dependencies/configuration: depends on builtin template records exposing `TemplateHead`, argument subclasses (`Template`, `Class`, `NTTP`, `BuiltinNTTP`), and fields like `TypeName`, `IsVariadic`. Uses hardcoded support only for builtin NTTP types `size_t` and `uint32_t`.
- Integration role: provides generated plumbing for Clang builtin templates so semantic code can reconstruct the template parameter list for a builtin template kind.
- Risks:
  - Global string accumulation means emitter state is process-global; reuse assumptions matter.
  - Unsupported `TypeName` or arg subclass fails hard with `PrintFatalError`.
  - The recursive depth/position logic is easy to break if new parameter kinds or nesting rules are added.
- Study notes:
  - The output mode is bifurcated by `CREATE_BUILTIN_TEMPLATE_PARAMETER_LIST`.
  - This backend is small but schema-sensitive; extending builtin template arg kinds requires touching the recursive parser, not just the `.td` schema.
