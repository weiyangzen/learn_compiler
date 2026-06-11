# Research: sources/llvm-project/clang/test/Preprocessor/Inputs/microsoft-header-search/a/b/include3.h

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/Preprocessor/Inputs/microsoft-header-search/a/b/include3.h`
Purpose: nested include fixture using `#pragma once`, then including `findme.h` and `falsepos.h`. Integration role: tests Microsoft-style header search that prefers includer-relative paths through nested directories. Risks/study notes: inclusion order matters because one candidate `findme.h` is intentionally wrong elsewhere.
