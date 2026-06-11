# Research: sources/llvm-project/llvm/lib/ProfileData/SampleProfReader.cpp

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/SampleProfReader.cpp`
Purpose: implements text, raw-binary, ext-binary, and GCC AutoFDO sample-profile readers plus format detection and remapping setup. Important symbols/config are `SampleProfileReader::{create,computeSummary,dump,dumpJson}`, text parsers `ParseHead/ParseLine`, binary helpers `readNumber/readProfile/readFuncProfile`, ext-binary section readers `readOneSection/readFuncOffsetTable/readFuncProfiles/readFuncMetadata`, GCC reader methods, and hidden option `profile-isfs`.

Dependencies: memory buffers, zlib decompression, JSON, LEB128, module/VFS support, remapping via `SymbolRemappingReader`, and many `FunctionSamples` global flags. Integration role: main ingestion path from profile artifacts into LLVM’s in-memory `SampleProfileMap`, including selective loading for module-guided ext-binary reads. Risks/study notes: parsing is format-specific and stateful; many code paths mutate global profile mode flags, offset tables are interpreted differently for CS/MD5/remapped profiles, and text parsing relies on indentation/colon heuristics that are intentionally permissive for mangled/unmangled symbol mixtures.
