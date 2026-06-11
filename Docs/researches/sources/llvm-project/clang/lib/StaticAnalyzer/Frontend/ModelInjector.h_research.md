# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/ModelInjector.h

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/ModelInjector.h`
Purpose: declares `ModelInjector` as a `CodeInjector` that supplies synthetic bodies from model files. Important symbols/configuration: `getBody(const FunctionDecl*)`, `getBody(const ObjCMethodDecl*)`, private `onBodySynthesis`, stored `CompilerInstance &CI`, and `llvm::StringMap<Stmt *> Bodies`. Integration role: public interface consumed by analysis setup when `model-path` is configured. Study notes/risk: header comments document lazy synthesis, shared compiler resources, and redundant memoization with `BodyFarm`; the key design limitation is per-name storage.
