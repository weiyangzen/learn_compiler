# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-speculative-vtable.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-speculative-vtable.cpp`
- Purpose: ensures speculative `available_externally` vtables do not get CFI bitset entries.
- Key pieces: class `A` with out-of-line destructor and global `A a`.
- Integration / risks / study notes: narrow LTO/optimization regression preventing stale or misleading type metadata for speculative definitions.
