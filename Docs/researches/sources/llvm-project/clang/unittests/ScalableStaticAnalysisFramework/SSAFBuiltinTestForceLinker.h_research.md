# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/SSAFBuiltinTestForceLinker.h

Source group: `group-006126-62e334545217`
Grouped report: `Docs/researches/groups/group-006126-62e334545217_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/SSAFBuiltinTestForceLinker.h`
- Purpose: forces linker retention of test-only static registration TUs by referencing exported anchor symbols.
- Important symbols: `extern volatile int ...AnchorSource` declarations paired with `[[maybe_unused]] static int ...AnchorDestination = ...`.
- Dependencies: none beyond C++ linkage; it relies on anchor globals defined in extractor/format registration source files.
- Integration role: critical for registry-based tests in static-library/linker-dead-strip environments; without these references, registration side effects may never reach the test binary.
- Risks: manual list must stay synchronized with all required test registrants.
- Study notes: covers built-in no-op extractor, mock extractors, failing/mock serialization formats, and `FancyAnalysisData`.
