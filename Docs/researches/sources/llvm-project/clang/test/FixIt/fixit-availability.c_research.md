# Research: sources/llvm-project/clang/test/FixIt/fixit-availability.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-availability.c`
Checks automatic insertion of an `if (__builtin_available(...))` guard around a call to a newer macOS API. It verifies the two inserted text edits around `function();` and also asserts no inappropriate fix-it is suggested for a struct field typed as a new API. Risk: multiline insertion formatting is part of the contract.
