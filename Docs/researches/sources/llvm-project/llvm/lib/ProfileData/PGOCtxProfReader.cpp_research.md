# Research: sources/llvm-project/llvm/lib/ProfileData/PGOCtxProfReader.cpp

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/PGOCtxProfReader.cpp`
Purpose: reads LLVM contextual PGO bitstream data into `PGOCtxProfile`, including root contexts, nested callsite contexts, flat profiles, and YAML conversion for inspection. Key symbols are `PGOCtxProfileReader::{readMetadata, readProfile, loadContexts, loadFlatProfiles, loadProfiles}`, `PGOCtxProfContext::getOrEmplace`, and the local `toYaml(...)` overloads.

Dependencies: LLVM bitstream cursor APIs, `InstrProfError`, block/record enums from `PGOCtxProfWriter.h`, and YAML low-level output APIs. Integration role: this is the consumer side of the custom ctx-prof binary format used during IPO/profile maintenance. Risks/study notes: the parser tolerates unknown records but is strict about structure and duplicates; `tryGetNextKnownBlockID` swallows cursor errors via `consumeError`, and YAML serialization assumes non-empty callsite maps when computing the max callsite index.
