# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-debugloc.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-debugloc.c`
Purpose: checks trap calls created by sanitizer merging retain sensible debug locations: merged optimized traps use line `0`, unmerged `optnone` traps preserve distinct inlined-at source sites. Important symbols are `foo` and `bar`. Integration is optimizer trap merging plus artificial debug frames; risk is pass-order sensitivity.
