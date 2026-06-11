# Research: sources/llvm-project/clang/tools/clang-diff/ClangDiff.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-diff/ClangDiff.cpp`
Purpose: CLI front-end for `clang::tooling::ASTDiff`, supporting AST dumps, JSON dumps, textual change reports, and HTML side-by-side diffs. Important symbols/config: LLVM `cl::opt` flags (`-ast-dump`, `-ast-dump-json`, `-dump-matches`, `-html`, `-stop-diff-after`, `-s`, `-p`, extra arg adjusters), `getAST`, `printHtmlForNode`, `printNodeAsJson`, and `printDstChange`. Dependencies/integration: builds `ASTUnit`s via `ClangTool`/`CompilationDatabase`, constructs `diff::SyntaxTree`/`diff::ASTDiff`, and emits either machine-readable or interactive HTML output with embedded JS. Risks/study notes: output formatting is hand-rolled (HTML/JSON escaping paths are worth auditing); compilation DB fallback silently runs without flags; the HTML viewer logic depends on AST node/source offset consistency.
