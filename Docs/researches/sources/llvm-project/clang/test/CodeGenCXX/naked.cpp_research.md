# Research: sources/llvm-project/clang/test/CodeGenCXX/naked.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/naked.cpp`
Purpose: verifies `__attribute__((naked))` member functions still emit a body containing raw asm and no normal prologue/epilogue expectations in IR. Key symbol is `TestNaked::NakedFunction`. Dependencies/integration: target-independent IR check with Windows and non-Windows runs. Risks/study notes: minimal smoke test; semantics beyond presence of inline asm are not asserted.
