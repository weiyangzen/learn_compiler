# Research: sources/llvm-project/llvm/lib/ProfileData/SampleProf.cpp

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/SampleProf.cpp`
Purpose: defines core sample-profile data behavior: error category/messages, serialization helpers, pretty-printing, symbol-list handling, context trimming/merging, and CS-to-base-profile conversion. Important symbols include `sampleprof_category`, `serializeTypeMap`, `SampleRecord::{merge,serialize}`, `FunctionSamples::{print,findFunctionSamples,findFunctionSamplesAt,findAllNames}`, `ProfileSymbolList::{read,write}`, `SampleContextTrimmer::trimAndMergeColdContextProfiles`, and `ProfileConverter`.

Dependencies: debug metadata, pseudo-probe utilities, `SampleProfReader.h`, LEB128 encoding, command-line opts `profile-symbol-list-cutoff` and `generate-merged-base-profiles`. Integration role: shared implementation layer underpinning both sample-profile readers/writers and context-sensitive profile transformations. Risks/study notes: many behaviors are gated by mutable global statics on `FunctionSamples`; context conversion mutates `ProfileMap` while walking the constructed trie, and name matching falls back to “largest total samples” only for indirect calls with empty callee name.
