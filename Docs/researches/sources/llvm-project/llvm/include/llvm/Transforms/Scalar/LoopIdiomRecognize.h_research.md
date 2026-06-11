# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopIdiomRecognize.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopIdiomRecognize.h`
Purpose: declares loop idiom recognition and its shared disable flags. Key symbols: `DisableLIRP` static booleans (`All`, `Memset`, `Memcpy`, `Strlen`, `Wcslen`, `HashRecognize`), `LoopIdiomRecognizePass`. Dependencies: loop analysis manager. Integration: loop-to-library/canonical idiom replacement pass with globally visible feature-disable flags. Risks/study notes: static flags are effectively process-global configuration and affect all uses of the pass.
