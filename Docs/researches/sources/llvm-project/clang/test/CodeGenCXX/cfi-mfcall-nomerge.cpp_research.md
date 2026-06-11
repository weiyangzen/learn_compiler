# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall-nomerge.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall-nomerge.cpp`
- Purpose: compares unmerged and merged trap generation for repeated CFI-mfcall checks.
- Key pieces: `B1/B2/B3/S`, member-pointer call function `f`, and RUN lines toggling `-fsanitize-merge=cfi-mfcall`.
- Integration / risks / study notes: shows how the frontend/IR builder may deduplicate identical trap blocks under optimization without changing check semantics; very CFG-structure-sensitive.
