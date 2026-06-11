# Research: sources/llvm-project/clang/include/clang/Basic/OffloadArch.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OffloadArch.h`
- Enumerates offloading processor identifiers and helper classification APIs.
- Important symbols:
  - `enum class OffloadArch` spans NVIDIA `SM_*`, AMD `GFX*`, `AMDGCNSPIRV`, `Generic`, Intel CPU `GRANITERAPIDS`, Intel GPU `BMG_G21`, plus defaults `CudaDefault` and `HIPDefault`.
  - Helpers: `IsNVIDIAOffloadArch`, `IsAMDOffloadArch`, `IsIntelCPUOffloadArch`, `IsIntelGPUOffloadArch`, `IsIntelOffloadArch`.
  - Conversion APIs: `OffloadArchToString`, `OffloadArchToVirtualArchString`, `StringToOffloadArch`, `OffloadArchToTriple`.
- Dependencies/configuration:
  - Forward-declares LLVM `StringRef` and `Triple`.
- Integration role:
  - Shared architecture vocabulary for CUDA/HIP/OpenMP offloading option parsing and target triple selection.
- Risks:
  - Classification helpers rely on enum range ordering.
  - AIX name conflict required `SM_32_`, so consumers must not assume identifier spelling equals CLI spelling.
- Study notes:
  - The enum mixes real hardware and “generic/testing” entries; downstream handling likely treats them differently.
