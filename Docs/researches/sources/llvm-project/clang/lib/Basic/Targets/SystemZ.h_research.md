# Research: sources/llvm-project/clang/lib/Basic/Targets/SystemZ.h

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/SystemZ.h`
- Purpose: Declares `SystemZTargetInfo` and encodes SystemZ/zOS ABI, data layout, feature, calling convention, and address-space behavior.
- Important symbols/configuration: `ZOSAddressMap` gives special meaning to `ptr32_uptr`; constructor sets 64-bit pointer model, 128-bit long double, z/OS-specific TLS/vector alignment behavior, and half-type handling; `initFeatureMap` derives frontend features from ISA revision; `handleTargetFeatures` translates `+transactional-execution`, `+vector`, `+soft-float`, `+unaligned-symbols` into booleans.
- Dependencies/integration: Overrides many `TargetInfo` hooks used by semantic analysis and codegen, including CPU validation, asm constraint conversion, ABI string selection (`"vector"`), address-space-sensitive pointer width, EH register mapping, and interference sizes.
- Risks/study notes: `HasVector &= !SoftFloat` silently disables vector ABI under soft-float; `MaxVectorAlign` comment notes an intentional mismatch between `DataLayout` and frontend alignment policy; z/OS pointer width changes by language address space, so pointer-size bugs can hide in addrspace-sensitive paths.
