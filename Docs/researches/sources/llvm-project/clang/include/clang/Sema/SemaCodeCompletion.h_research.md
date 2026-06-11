# Research: sources/llvm-project/clang/include/clang/Sema/SemaCodeCompletion.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaCodeCompletion.h`
- Purpose: large code-completion service surface for parser/sema integration across C/C++, ObjC, preprocessor, templates, modules, and signature help.
- Important symbols: `CodeCompleter`, `HeuristicResolver Resolver`, `ParserCompletionContext`, dozens of `CodeComplete*` entrypoints, and signature-help producers like `ProduceCallSignatureHelp` and `ProduceTemplateArgumentSignatureHelp`.
- Dependencies: heavy on AST type/expr APIs, parser data structures (`DeclSpec`, `Declarator`, `Designation`, `LambdaIntroducer`), module loading, and completion result allocators/consumers.
- Integration role: this class is the semantic side of interactive tooling, consuming parser position/context and emitting ranked completion/signature candidates.
- Risks/study notes: the API is intentionally wide and stateful; behavior likely depends on precise parser context enums and preferred-type propagation, so tests around ambiguous or recovery states are important.
