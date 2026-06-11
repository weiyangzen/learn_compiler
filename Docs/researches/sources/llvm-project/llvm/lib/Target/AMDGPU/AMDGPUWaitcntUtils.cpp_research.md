# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitcntUtils.cpp

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitcntUtils.cpp`
- **Purpose:** Small utility implementation for wait-counter enumeration and encoding/decoding helpers.
- **Important symbols/configuration:** `inst_counter_types`, `getInstCounterName`, `decodeWaitcnt`, `encodeWaitcnt`, plus gfx12 split-counter helpers `decodeLoadcntDscnt`, `decodeStorecntDscnt`, `encodeLoadcntDscnt`, `encodeStorecntDscnt`.
- **Dependencies:** Wraps lower-level encoding helpers from `AMDGPUBaseInfo`.
- **Integration role:** Shared utility layer for passes/assemblers that need symbolic `s_waitcnt` manipulation.
- **Risks:** Counter naming/encoding must stay synchronized with ISA-version-specific helper logic elsewhere.
- **Study notes:** This file is mostly adapter code; the real bitfield semantics live in the parser/base-info helpers it calls.
