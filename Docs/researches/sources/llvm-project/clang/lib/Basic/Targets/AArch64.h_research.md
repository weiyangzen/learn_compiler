# Research: sources/llvm-project/clang/lib/Basic/Targets/AArch64.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/AArch64.h`
- Purpose: Declares the AArch64 target-info class hierarchy and the state used by the implementation file.
- Important symbols/config: `AArch64AddrSpace` plus `ARM64AddrSpaceMap`; `AArch64TargetInfo` stores the full feature bitset (`HasAES`, `HasSME2p2`, `HasPAuthLR`, etc.), `FPU` mode enum, `ArchInfo`, ABI string, and `HasFeatureLookup`; declares macro helpers for Armv8.1-A through Armv9.7-A.
- Dependencies/integration: subclasses cover endian variants and OS/ABI personalities (`WindowsARM64TargetInfo`, `MicrosoftARM64TargetInfo`, `AppleMachOAArch64TargetInfo`, `DarwinAArch64TargetInfo`); hooks directly into `TargetInfo` virtual API for builtins, asm, ABI, calling conventions, target attributes, address spaces, and pointer widths.
- Risks: header exposes a very wide mutable feature surface, so adding a new architectural extension requires synchronized changes in parsing, macro emission, lookup, and possibly subclass behavior; address-space indices must match Clang `LangAS` ordering.
- Study notes: this header is the checklist for any AArch64 feature addition; compare its feature booleans with `computeFeatureLookup()` and `handleTargetFeatures()` in the `.cpp`.
