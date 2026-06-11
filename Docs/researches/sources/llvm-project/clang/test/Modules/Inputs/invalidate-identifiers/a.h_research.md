# Research: sources/llvm-project/clang/test/Modules/Inputs/invalidate-identifiers/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/invalidate-identifiers/a.h`
Macro cascade `DEPTH_0`..`DEPTH_B` generates many typedef identifiers from `i`, then declares `extern i v;`. Role is forcing identifier-table reallocation during module load. Risk/study: explosion of identifiers is intentional.
