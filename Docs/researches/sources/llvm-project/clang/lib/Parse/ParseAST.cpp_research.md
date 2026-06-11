# Research: sources/llvm-project/clang/lib/Parse/ParseAST.cpp

Source group: `group-004950-3dd4e21ab13e`
Grouped report: `Docs/researches/groups/group-004950-3dd4e21ab13e_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseAST.cpp`
- Purpose: implements the top-level `clang::ParseAST` entrypoints that drive parsing of a translation unit with `Sema` and an `ASTConsumer`.
- Important symbols: `ResetStackCleanup` and `PrettyStackTraceParserEntry` improve crash recovery/stack traces; the public `ParseAST(Preprocessor&, ASTConsumer*, ASTContext&, ...)` constructs `Sema`; the `ParseAST(Sema&, ...)` overload enables statistics, initializes template-instantiation callbacks, creates `Parser`, enters the main source file, runs the top-level declaration loop, handles weak top-level decls, finalizes callbacks, and optionally prints stats.
- Dependencies: `Parser`, `Sema`, `Preprocessor`, `ASTConsumer`, `ExternalASTSource`, code completion, template-instantiation callbacks, LLVM crash-recovery and time-tracing support.
- Integration role: this is the orchestration layer for the frontend parse phase, connecting preprocessing, parsing, semantic actions, consumers, profiling, and crash-safety.
- Risks: callback initialization/finalization is manually managed here because `Sema` finalization is not guaranteed under `-disable-free`; `HaveLexer` guards edge cases such as PCH-through-header scenarios; early `HandleTopLevelDecl` failure aborts parsing.
- Study notes: the timed scope is labeled `"Frontend"` and can attach the main file’s real path in verbose mode; parsing runs under a `PotentiallyEvaluated` expression context for top-level constructs.
