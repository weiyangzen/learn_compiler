# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/MemoryFlags.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/MemoryFlags.h`
Purpose: defines portable memory-protection and allocation-lifetime enums plus a compact `AllocGroup` key type. Important symbols/config: `MemProt`, `MemLifetime`, `AllocGroup`, `AllocGroupSmallMap`, and conversion helpers to/from `sys::Memory::ProtectionFlags`. Dependencies/integration: used by target-process control and memory-manager code to group segments by permissions/lifetime. Risks/study notes: `fromSysMemoryProtectionFlags` appears to contain a visible bug: when `MF_EXEC` is set it ORs `MemProt::None` instead of `MemProt::Exec`; this would silently drop execute permission on reverse conversion.
