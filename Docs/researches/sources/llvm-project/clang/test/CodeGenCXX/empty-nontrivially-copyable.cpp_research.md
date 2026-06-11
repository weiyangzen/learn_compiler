# Research: sources/llvm-project/clang/test/CodeGenCXX/empty-nontrivially-copyable.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/empty-nontrivially-copyable.cpp`

- Purpose: checks ABI passing rules for empty but non-trivially-copyable class types.
- Important symbols/config: `Empty` with copy ctor and member `check`; `foo(Empty)` must take the object indirectly; `caller` builds a temporary copy before call.
- Dependencies/integration: tests Itanium ABI argument passing/classification for empty non-trivial types on ARM iOS targets.
- Risks/study notes: empty does not mean register/no-storage passing when copy semantics are non-trivial; the hidden temporary is the key ABI behavior.
