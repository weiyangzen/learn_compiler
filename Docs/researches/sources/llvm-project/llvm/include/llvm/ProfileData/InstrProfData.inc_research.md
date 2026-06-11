# Research: sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfData.inc

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfData.inc`
- Purpose: macro-driven shared ABI definition for instrumentation profiling runtime/compiler/tooling, covering per-function records, raw header layout, coverage map records, section names, value profiling serialization, and memop bucketing helpers.
- Important symbols/config: `INSTR_PROF_RAW_VERSION 10`, `INSTR_PROF_INDEX_VERSION 13`, `INSTR_PROF_COVMAP_VERSION 6`; profile variant bits like `VARIANT_MASK_IR_PROF`, `VARIANT_MASK_DBG_CORRELATE`, `VARIANT_MASK_MEMPROF`, `VARIANT_MASK_TEMPORAL_PROF`; section-name macros for ELF/Mach-O/COFF; `ValueProfRecord`/`ValueProfData`; `InstrProfValueData`; `INSTR_PROF_RAW_MAGIC_{32,64}`.
- Dependencies/config: deliberately includable under different activation macros to emit struct fields, LLVM IR constants, serializers, and runtime helpers from one source of truth.
- Integration role: this file is the core schema boundary between compiler-generated instrumentation, compiler-rt runtime dumping, and LLVM host-side readers/writers.
- Risks: any field reorder/add/remove is ABI and on-disk format sensitive; duplicated copy in compiler-rt must stay synced; variant bits and section-name macros must match reader/writer/runtime logic exactly.
- Study notes: start with `INSTR_PROF_DATA`, `INSTR_PROF_RAW_HEADER`, `VALUE_PROF_KIND`, and `INSTR_PROF_COMMON_API_IMPL`; the memop helpers at the end define observable bucket semantics for `IPVK_MemOPSize`.
