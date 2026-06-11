# Research: sources/llvm-project/clang/include/clang/Tooling/RefactoringCallbacks.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/RefactoringCallbacks.h`
- Matcher-based refactoring convenience layer for ASTMatcher users.
- `RefactoringCallback` accumulates `Replacements`; `ASTMatchRefactorer` wires callbacks into a `MatchFinder` and file-grouped output map; built-in callbacks support text/template/stmt replacement and if-body extraction.
- Risk/study note: these are structurally simple but depend on correct source extraction and bound-node IDs from matcher results.
