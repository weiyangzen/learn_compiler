# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/ModelConsumer.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/ModelConsumer.h`
- `ModelConsumer` is the AST consumer used for analyzer model files; it collects function-definition bodies into a `StringMap<Stmt*>`.
- Main hook is `HandleTopLevelDecl`, so top-level declaration filtering/collection happens incrementally during parse.
- Integration role is narrow but important: it is the sink paired with `ParseModelFileAction`.
