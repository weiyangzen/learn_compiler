# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsanInstrumentation.h

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsanInstrumentation.h`
Purpose: declares the AMDGPU ASan helper API used by target-side instrumentation passes. Important symbols are the three exported helpers `getRedzoneSizeForGlobal`, `instrumentAddress`, and `getInterestingMemoryOperands`; dependencies pull in AMDGPU target headers, memory-utils helpers, ASan headers, IR building utilities, and pass infrastructure. Integration/study notes: this header is an implementation-facing utility surface rather than a generic sanitizer API, so most useful follow-up study is in callers that choose when and where to invoke these helpers.
