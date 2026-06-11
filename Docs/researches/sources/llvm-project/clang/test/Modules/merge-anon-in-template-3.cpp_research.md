# Research: sources/llvm-project/clang/test/Modules/merge-anon-in-template-3.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-anon-in-template-3.cpp`
Purpose/role: same anonymous-union merge area as `-2`, but the second header unit imports the first instead of redefining the template. Important symbols/configuration: `hu-02.h` does `import "hu-01.h";` then defines `f(S<int> s = {})`. Dependencies/integration: header-unit import graph is explicit rather than parallel. Risks/study notes: useful to compare with `-2` to separate “merge duplicated definitions” from “reuse imported definition”.
