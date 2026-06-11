# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPConstants.h

Source group: `group-006195-1e63deff8a40`
Grouped report: `Docs/researches/groups/group-006195-1e63deff8a40_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPConstants.h`
- Purpose: shared constants and enums used across OpenMP frontend/runtime/device code, especially runtime ABI-aligned identifiers and bit flags.
- Important symbols/configuration:
  - Macro-generated enums from `OMPKinds.def`: `InternalControlVar`, `ICVInitValue`, `RuntimeFunction`, `DefaultKind`, `IdentFlag`.
  - ABI/version constants:
    - `OMP_KERNEL_ARG_VERSION = 4`
    - `OMP_KERNEL_ARG_MIN_VERSION_WITH_DYN_PTR = 3`
  - `OMPScheduleType` mirrors runtime `sched_type`, including algorithm bases and modifier bitmasks.
  - `OpenMPOffloadMappingFlags` defines target mapping ABI bits, including high bits for `OMP_MAP_MEMBER_OF`.
  - Other shared enums: `OMPDynGroupprivateFallbackType`, reserved device IDs, `AddressSpace`, `OMPInteropType`, `OMPAtomicCompareOp`, `RTLDependInfoFields`, `RTLDependenceKindTy`, `WorksharingLoopType`.
  - Includes `OMPDeviceConstants.h` at the end.
- Dependencies:
  - Uses `BitmaskEnum.h` and generated `OMP.h`/`OMPKinds.def` metadata.
  - Values must stay synchronized with runtime headers like `kmp.h` and `interop.h`.
- Integration role:
  - ABI vocabulary shared between frontend lowering, device codegen, plugins, and runtime.
  - Provides canonical flag values for offloading descriptors and schedule encodings.
- Risks:
  - Synchronization comments indicate real coupling risk with runtime headers; value drift would be ABI-breaking.
  - Some enums mix semantic categories and bitmask usage in one type; callers must treat them carefully.
  - Typo/comment quality (`constans`, `defintion`, `algorithims`) is harmless but hints this file is maintained manually.
- Study notes:
  - Separate the macro-generated enum block from the hand-authored ABI constants block.
  - `OpenMPOffloadMappingFlags` is especially important for understanding host/device mapping descriptors.
