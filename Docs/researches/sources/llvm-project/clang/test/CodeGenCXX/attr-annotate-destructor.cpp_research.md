# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-annotate-destructor.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-annotate-destructor.cpp`
- Purpose: Checks annotation handling on destructors, including emission of `llvm.global.annotations`.
- Key points: `k::~k() __attribute__((annotate("")))` and `m() { k(); }` are enough to force annotation metadata emission; the check anchors on `@llvm.global.annotations`. Study note: this is partly a no-crash test and partly metadata-presence verification.
