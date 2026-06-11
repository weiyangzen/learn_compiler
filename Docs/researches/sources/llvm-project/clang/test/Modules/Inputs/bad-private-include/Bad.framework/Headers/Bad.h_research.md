# Research: sources/llvm-project/clang/test/Modules/Inputs/bad-private-include/Bad.framework/Headers/Bad.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/bad-private-include/Bad.framework/Headers/Bad.h`
Public header importing `<Bad/Shared.h>` even though shared header is private. Role is bad private-include diagnostic test. Risk/study: path policy violation is intentional.
