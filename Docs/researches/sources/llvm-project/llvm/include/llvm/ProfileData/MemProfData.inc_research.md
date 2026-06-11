# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProfData.inc

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfData.inc`
- Purpose: shared raw MemProf runtime/binary-format definition for compiler-rt and LLVM host tools.
- Important symbols/config: `MEMPROF_RAW_MAGIC_64`, `MEMPROF_RAW_VERSION 5`, supported versions `{3,4,5}`, `MEMPROF_BUILDID_MAX_SIZE 32`; packed `Header`, `SegmentEntry`, and raw `MemInfoBlock`; histogram helpers `encodeHistogramCount`/`decodeHistogramCount`; compression constants `MantissaBits 12`, `ExponentBits 4`.
- Dependencies/config: includes `MIBEntryDef.inc`; uses packed layout and raw pointers/`uintptr_t` because this models runtime memory dumps.
- Integration role: raw memprof readers parse exactly these structs before converting to indexed/portable forms.
- Risks: packed structs and embedded `uintptr_t` make host/target/layout assumptions critical; `MemInfoBlock::Merge` mutates histogram ownership semantics by reusing the longer histogram pointer; raw-version compatibility matters because old runtime profiles remain supported.
- Study notes: focus on `Header`, `SegmentEntry`, `MemInfoBlock` construction/merge, and the histogram compaction format because these determine raw profile decoding.
