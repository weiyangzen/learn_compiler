# Research: sources/llvm-project/clang/lib/Format/MacroCallReconstructor.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/MacroCallReconstructor.cpp`
Purpose: rebuilds spelled macro-call structure from formatted expanded `UnwrappedLine`s so original macro calls can inherit expansion-derived formatting semantics.

Important symbols/configuration:
- `forEachToken(...)`: walks line tree recursively with parent/first-token context.
- `MacroCallReconstructor::addLine()`: feeds expanded lines into reconstruction.
- `add()`, `prepareParent()`, `getParentInResult()`, `reconstruct()`, `startReconstruction()`, `reconstructActiveCallUntil()`, `endReconstruction()`, `processNextReconstructed()`: core reconstruction state machine.
- `finalize()` and `createUnwrappedLine()` convert internal reconstructed tree back to formatter `UnwrappedLine`.
- Internal types: `LineNode`, `ReconstructedLine`, `Expansion`, `MacroCallState`.

Dependencies:
- `Macros.h`, `UnwrappedLineParser.h`, `FormatToken` macro metadata.
- LLVM debug utilities and dense sets.

Integration role:
- Second half of macro formatting support after expansion: expansion is parsed/formatted first, then reconstruction maps that structure back onto original macro-call tokens.
- Preserves child-line relationships for arguments and nested macro calls.

Risks:
- Very stateful algorithm with parallel stacks/maps (`ActiveExpansions`, `ActiveReconstructedLines`, `MacroCallStructure`, `SpelledParentToReconstructedParent`).
- Relies on precise `MacroCtx` expansion-stack invariants.
- Comments note graceful degradation for malformed macros / extra arguments; formatting may be suboptimal rather than rejected.

Study notes:
- Read together with `Macros.h` comments and `MacroExpander.cpp`.
- Key idea: tokens in reconstructed lines alias expanded-stream tokens to reuse annotation results.
