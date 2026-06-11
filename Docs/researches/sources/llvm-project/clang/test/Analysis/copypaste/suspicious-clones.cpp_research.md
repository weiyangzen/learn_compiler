# Research: sources/llvm-project/clang/test/Analysis/copypaste/suspicious-clones.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/suspicious-clones.cpp`
Main suspicious-clone suite where most of a clone matches but one referenced identifier differs. It covers locals, globals, multiple possible fix suggestions, suppression interaction with `[[clang::suppress]]`, and clone groups with many candidate pairs. Risk/study note: the checker is expected to emit at most one warning per clone group while still attaching notes to all relevant peers.
