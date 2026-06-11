# Research: sources/llvm-project/clang/test/Preprocessor/Inputs/search-path-usage/a/a.h

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/Preprocessor/Inputs/search-path-usage/a/a.h`
Purpose: tests `#include_next "a.h"` in a search-path-usage context. Integration role: forces traversal into the next directory, revealing which search paths were consumed. Risks/study notes: comment `#a-include-next` is probably matched by a driver test.
