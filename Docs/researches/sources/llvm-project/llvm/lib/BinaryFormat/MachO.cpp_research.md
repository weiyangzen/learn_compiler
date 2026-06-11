# Research: sources/llvm-project/llvm/lib/BinaryFormat/MachO.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/MachO.cpp`
- Purpose: derives Mach-O CPU type and subtype values from LLVM `Triple`.
- Important symbols: subtype helpers `getX86SubType`, `getARMSubType`, `getARM64SubType`, `getPowerPCSubType`, `getRISCVSubType`; error helper `unsupported`; public `MachO::getCPUType`, `getCPUSubType`, and pointer-auth overload of `getCPUSubType`.
- Dependencies: `MachO.h`, `Triple`, `ARMTargetParser`, LLVM `Expected`/`Error`.
- Integration role: canonical triple-to-header encoding logic for Mach-O emitters and tools.
- Risks: support is intentionally narrow; non-Mach-O triples are rejected; ARM defaults unknown variants to `CPU_SUBTYPE_ARM_V7`; pointer-auth ABI versioning is only allowed on `arm64e` and restricted to 4 bits.
- Study notes: subtype selection depends on parsed ARM architecture strings rather than only broad triple arch classes.
