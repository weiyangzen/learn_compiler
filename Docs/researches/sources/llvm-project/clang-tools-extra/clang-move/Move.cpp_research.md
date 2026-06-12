# Research: sources/llvm-project/clang-tools-extra/clang-move/Move.cpp

## Purpose
This file implements clang-move's AST matching, include capture, declaration extraction, helper-dependency filtering, replacement generation, and final cleanup.

## Important APIs and Data Structures
It defines custom AST matchers, `FindAllIncludes` PP callback, several match callbacks for functions/classes/variables/type aliases/enums, helpers for full source ranges and namespace wrapping, and `ClangMoveTool` methods. Replacements are accumulated in `ClangMoveContext::FileToReplacements`.

## Control Flow
`registerMatchers` builds matchers for old header declarations, forward declarations, old cc using declarations, helpers, helper references, and requested moved symbols. `run` records matched declarations. `addIncludes` categorizes includes from old header/cc and remembers old-header self-include ranges. At TU end, dump mode reports declarations; otherwise move-all may copy entire old files, or normal mode inserts generated new-file content, removes moved/unused old declarations, adds dependency includes, and cleans replacements.

## Dependencies
It depends on Clang AST matchers, SourceManager, Lexer, Preprocessor callbacks, Format cleanup, Rewriter replacements, LLVM paths/debugging, and `HelperDeclRefGraph`.

## Integration Points
The tool implementation is driven by `ClangMoveAction` and used by the CLI. Helper graph results decide which old.cc helper declarations move to new.cc and which unused helpers are deleted from old.cc.

## Risks
Source rewriting depends on accurate full declaration ranges, comment handling, macro exclusion, and formatting cleanup. Unsupported declaration kinds, templates, symlinks, and include path minimization can affect correctness. The code reports some replacement conflicts but continues.

## Test/Build Signals
High-value tests should cover namespace preservation, comment deletion, helper transitive dependencies, include replacement, move-all, old/new dependency options, symlink paths, and formatting cleanup.
