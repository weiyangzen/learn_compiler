# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/PerfSupportPlugin.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/PerfSupportPlugin.cpp`
- Purpose: Builds perf JIT registration payloads from linked code and enqueues runtime registration actions so Linux `perf` can attribute JITed code, optionally with DWARF-based source info and unwind data.
- Important symbols/configuration: `createX64EHFrameHeader` fabricates a minimal `.eh_frame_hdr` when absent on ELF/x86_64; `getCodeLoadRecord`, `getDebugInfoRecord`, and `getUnwindingRecord` build perf record structures; `PerfSupportPlugin` constructor/destructor call executor hooks `llvm_orc_registerJITLoaderPerfStart/End`; `modifyPassConfig` adds a post-fixup pass that batches records and schedules `llvm_orc_registerJITLoaderPerfImpl`.
- Dependencies: `DebugInfoSupport`, `lookupAndRecordAddrs`, SPS wrapper serialization for `SPSPerfJITRecordBatch`, DWARF line info, and ELF-only section conventions.
- Integration role: JITLink plugin for perf integration, operating entirely via alloc actions after code layout/fixups are known.
- Risks: ELF-only; unwind support is partial and architecture-sensitive; synthetic `.eh_frame_hdr` logic is x86_64-specific; debug-line address adjustment adds `0x40` based on perf’s recreated ELF header expectations, which is implementation-coupled.
- Study notes: This file is a compact example of turning linked graph metadata into external profiler protocol records.
