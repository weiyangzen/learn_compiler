# Research: sources/llvm-project/llvm/lib/ProfileData/SampleProfWriter.cpp

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/SampleProfWriter.cpp`
Purpose: writes sample profiles in text, raw-binary, and ext-binary formats, with optional pruning to meet output size targets. Important symbols/config are `SampleProfileWriter::{write,writeWithSizeLimitInternal,create}`, `DefaultFunctionPruningStrategy`, raw-binary `writeHeader/writeBody/writeSummary`, ext-binary section machinery `markSectionStart/addNewSection/writeOneSection/writeSecHdrTable`, and hidden option `extbinary-write-vtable-type-prof`.

Dependencies: compression/zlib, endian utilities including a local `SeekableWriter` for patching section tables, MD5/name-table logic, and profile-summary computation. Integration role: producer counterpart to `SampleProfReader.cpp`, including advanced ext-binary layouts (`DefaultLayout`, `CtxSplitLayout`) and metadata/offset tables for fast selective loading. Risks/study notes: format choice is constrained for CS/probe profiles, ext-binary section ordering is split between physical write order and logical header layout, and correctness depends on deterministic name/context table stabilization plus matching flag semantics with the reader.
