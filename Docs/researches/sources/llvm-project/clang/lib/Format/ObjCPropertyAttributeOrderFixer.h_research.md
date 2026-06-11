# Research: sources/llvm-project/clang/lib/Format/ObjCPropertyAttributeOrderFixer.h

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/ObjCPropertyAttributeOrderFixer.h`
Purpose: declares the ObjC property attribute ordering fixer.

Important symbols/configuration:
- `ObjCPropertyAttributeOrderFixer : public TokenAnalyzer`.
- Private helpers `analyzeObjCPropertyDecl` and `sortPropertyAttributes`.
- `SortOrderMap` stores style-derived priority.

Dependencies:
- `TokenAnalyzer.h`.

Integration role:
- Pass object for Objective-C property normalization in the formatting pipeline.

Risks:
- Private ordering map is initialized only from style; empty/partial style configs directly shape pass behavior.

Study notes:
- Header reflects a narrow, single-purpose fixer layered atop earlier token/line analysis.
