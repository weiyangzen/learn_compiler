# Research: sources/llvm-project/clang/test/Driver/gen-cdb-fragment.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/gen-cdb-fragment.c`
Purpose: validates `-gen-cdb-fragment-path` JSON fragment emission, naming, working-directory handling, suppression under `-###`, and precedence of `-MJ`. Important checks ensure the fragment contains directory/file/output/arguments and excludes the generation flag itself. Dependencies: filesystem ops (`rm`, `mkdir`, `ls`, `cat`). Risk/study note: file-emission behavior is side-effect based, so this is closer to integration testing than pure driver text checking.
