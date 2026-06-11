# Research: sources/llvm-project/llvm/include/llvm/Support/Mustache.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Mustache.h`
Purpose: Mustache templating engine built on LLVM JSON values. Important symbols: `mustache::Template`, `MustacheContext`, `Lambda`, `SectionLambda`, AST node forward decls, partial/lambda registration, `render()`, escape override support. Dependencies: `Error.h`, `StringMap`, intrusive lists, `Allocator`, `JSON.h`, `StringSaver`, `std::function`. Integration role: text-generation utility that parses a template into an AST, stores it in bump allocation, and renders against `llvm::json::Value` data. Risks/study notes: supported/unsupported Mustache features are explicitly limited; template/lambda/partial lifetimes are tied to `MustacheContext`; behavior depends on JSON typing conventions, so sections/variables likely inherit `json::Value` truthiness/serialization semantics from implementation.
