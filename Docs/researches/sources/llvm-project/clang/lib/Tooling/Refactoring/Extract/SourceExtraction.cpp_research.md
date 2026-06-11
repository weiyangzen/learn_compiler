# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Extract/SourceExtraction.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Extract/SourceExtraction.cpp`

- Purpose: computes whether semicolons must appear in the extracted function body and/or at the original call site after extraction.
- Important symbols: `isSemicolonAtLocation`, `isSemicolonRequiredAfter`, `areOnSameLine`, `ExtractionSemicolonPolicy::compute`.
- Core logic: distinguishes expressions, statements that inherently need no trailing `;`, statements whose range already includes or is followed by a semicolon, and fallback cases where both extracted/original sites need inserted semicolons.
- Dependencies: AST statement classes across C++, Objective-C, source manager, lexer token inspection.
- Integration role: helper used by extraction refactoring to preserve valid syntax when moving code.
- Risks: macro locations are avoided in line checks; behavior is heuristic and statement-class driven; formatting/odd source layouts may expose edge cases.
- Study notes: this file is narrow but important because extraction correctness often fails on punctuation, not just AST shape.
