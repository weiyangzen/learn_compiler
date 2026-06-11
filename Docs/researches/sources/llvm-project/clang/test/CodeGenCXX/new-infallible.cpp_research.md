# Research: sources/llvm-project/clang/test/CodeGenCXX/new-infallible.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/new-infallible.cpp`
Purpose: checks `-fnew-infallible` adds `nounwind` to builtin `operator new` declaration while preserving nonnull return assumptions. Key symbol is global `new_infallible = new int`. Dependencies/integration: compiler option affects declaration attributes, not source semantics. Risks/study notes: test compares flag ordering too, ensuring the last option wins.
