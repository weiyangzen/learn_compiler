# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-ehspec.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-ehspec.cpp`
Purpose: ensures MS thunks using `musttail` with `inalloca` parameters do not introduce EH terminate-scope scaffolding. Key symbols are `NonTrivial`, `A::f`, `B::f`, and thunk `?f@C@@G3AEXUNonTrivial@@@Z`. Dependencies/integration: i686 MSVC ABI, exceptions enabled, `inalloca` calling convention. Risks/study notes: regression is structural IR corruption: a thunk must remain a direct `musttail` forwarder without `invoke`.
