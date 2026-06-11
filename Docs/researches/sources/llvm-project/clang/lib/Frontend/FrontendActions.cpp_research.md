# Research: sources/llvm-project/clang/lib/Frontend/FrontendActions.cpp

Source group: `group-004917-d7a2fa3c8cef`
Grouped report: `Docs/researches/groups/group-004917-d7a2fa3c8cef_research.md`

## `sources/llvm-project/clang/lib/Frontend/FrontendActions.cpp`
- Purpose: concrete frontend action implementations for AST dumping/printing, PCH/PCM generation, module-interface builds, preprocessing/token dumping, PCH verification, module-info dumping, dependency-directive minimization, templight tracing, and HLSL-specific wrapping.
- Important symbols: `GeneratePCHAction`/`GenerateModuleAction` build `MultiplexConsumer`s around `PCHGenerator` and container writers; `TemplightDumpAction` installs `DefaultTemplateInstCallback`; `DumpModuleInfoAction` uses `DumpModuleInfoListener` to re-read AST control-block metadata.
- Dependencies: `ASTConsumer` factories, `ASTReader`/`ASTWriter`, module cache naming, YAML traits for `TemplightEntry`, dependency-directives scanner, HLSL root-signature parser, and standard Clang preprocessor/AST plumbing.
- Integration role: these are the user-visible action variants selected by frontend options; they mostly rely on `FrontendAction.cpp` for lifecycle and only specialize consumer creation or `ExecuteAction`.
- Risks and study notes: many outputs are ad hoc textual/JSON/YAML diagnostics rather than stable schemas; `DumpModuleInfoAction` assumes AST/module inputs and also inspects C++20 module structure via loaded submodules; HLSL wrapping depends on Sema existing early enough to register root-signature callbacks.
