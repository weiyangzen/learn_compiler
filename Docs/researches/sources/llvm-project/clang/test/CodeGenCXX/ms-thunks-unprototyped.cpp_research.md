# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-unprototyped.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-unprototyped.cpp`
Purpose: tests unsupported/late-supported unprototyped thunk forwarding cases where parameters or return types are incomplete or dependent, using variadic-style thunk signatures when needed. Important symbols are `A/B/C`, `B1/B2/S`, `DoNotInstantiate`, and `InstantiateLater`. Dependencies/integration: MS thunk emission, `musttail`, and vftable slot population with thunk symbols. Risks/study notes: helpful to separate “forward as varargs thunk is okay” from “return-adjusting with incomplete/variadic args is not” as seen in neighboring negative tests.
