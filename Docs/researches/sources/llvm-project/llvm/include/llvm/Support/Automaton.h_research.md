# Research: sources/llvm-project/llvm/include/llvm/Support/Automaton.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Automaton.h`
Provides a runtime driver for TableGen-generated DFAs, with optional NFA-path transcription through `internal::NfaTranscriber`. Important symbols are `Automaton<ActionT>`, `NfaStatePair`, `NfaPath`, and the transcription machinery built on `SpecificBumpPtrAllocator`; dependencies include `ArrayRef`, `DenseMap`, `SmallVector`, and `std::map/shared_ptr`. Risks are performance and semantics: the DFA transition table is eagerly cached in a `std::map`, transcription is explicitly much heavier than acceptance-only mode, and copied automata intentionally duplicate transcriber state for thread safety.
