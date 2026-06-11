# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPGridValues.h

Source group: `group-006195-1e63deff8a40`
Grouped report: `Docs/researches/groups/group-006195-1e63deff8a40_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPGridValues.h`
- Purpose: target-specific GPU grid/layout constants shared by clang, libomptarget plugins, and device RTLs.
- Important symbols/configuration:
  - `struct GV` packages slot size, warp size, team defaults, shared-buffer size, and workgroup size limits, with helpers `warpSlotSize()` and `maxWarpNumber()`.
  - Constant instances:
    - `AMDGPUGridValues64`
    - `AMDGPUGridValues32`
    - `NVPTXGridValues`
    - `SPIRVGridValues`
  - `getAMDGPUGridValues<wavesize>()` is a compile-time selector with `static_assert` on `32` or `64`.
- Dependencies:
  - No external dependencies beyond standard C++.
- Integration role:
  - Single shared definition point for values that must match across frontend codegen assumptions and runtime/device implementation.
  - Header comments document concrete use from clang, CUDA/HSA plugins, and device RTL builds.
- Risks:
  - These are cross-component tuning/ABI assumptions; mismatches between producer and consumer can cause incorrect launch geometry or shared-memory layout issues.
  - `SPIRVGridValues` currently reuses AMD-like defaults; portability assumptions may need revisiting for real targets.
- Study notes:
  - The main conceptual split is “static architecture defaults” vs “per-compilation target selection.”
  - `GV_Slot_Size`, `GV_Warp_Size`, and workgroup-size defaults are the highest-impact fields for runtime/codegen coordination.
