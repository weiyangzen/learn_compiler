# Research: sources/llvm-project/clang/test/Modules/no-transitive-macro-change.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-transitive-macro-change.cpp`
Purpose/role: verifies changing a directly imported header unit’s macro content changes the dependent header unit PCM. Important symbols/configuration: header unit `a.h` initially defines `A 43`, `b.h` imports `"a.h"` and defines `const int a = A;`, then `A2 44` is appended to `a.h`; rebuilt `b.v1.pcm` must differ from `b.pcm`. Dependencies/integration: explicit header-unit builds with `-fmodule-file`. Risks/study notes: demonstrates that macro state in imported header units affects dependent BMI output.
