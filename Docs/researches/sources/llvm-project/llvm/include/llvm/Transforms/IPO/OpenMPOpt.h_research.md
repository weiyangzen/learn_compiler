# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/OpenMPOpt.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/OpenMPOpt.h`
- Purpose: OpenMP-specific IPO entry points and helper queries.
- Important symbols: namespace `omp` helpers `containsOpenMP`, `isOpenMPDevice`, `isOpenMPKernel`, `getDeviceKernels`; passes `OpenMPOptPass` and `OpenMPOptCGSCCPass`.
- Dependencies/integration: both module and CGSCC variants exist; LTO phase can be threaded into each pass.
- Risks/study notes: the helper APIs expose the intended module classification model: host/device distinction and kernel discovery by `"kernel"` attribute.
