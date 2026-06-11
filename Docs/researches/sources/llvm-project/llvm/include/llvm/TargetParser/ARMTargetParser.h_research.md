# Research: sources/llvm-project/llvm/include/llvm/TargetParser/ARMTargetParser.h

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/ARMTargetParser.h`
- Purpose: public ARM target parser API and constexpr data tables for architectures, FPUs, CPUs, and extensions.
- Important symbols: `ARMABI`, `ArchExtKind` bitmask enum, `ExtName`, `ArchKind`, `CpuNames`, `FPUKind`, `FPUVersion`, `FPURestriction`, `NeonSupportLevel`, `ProfileKind`, `FPUName`, `ArchNames`, plus many parse/query helpers.
- Dependencies: consumes `ARMTargetParser.def` repeatedly to populate constexpr tables, relies on `ARMBuildAttributes`, `Triple`, and common parser helpers from `ARMTargetParserCommon.h`.
- Integration role: maps user-facing ARM strings into LLVM feature lists, ABI defaults, build-attribute values, and CPU/FPU defaults. It is both data registry and API surface.
- Risks/study notes: `ArchExtKind` uses a 64-bit mask with high bits reserved for unsupported/legacy extensions; that makes bitwise composition important. `operator--(ArchKind&)` hardcodes assumptions about the v8/v9 enum range. Several APIs return defaults based on both CPU and arch, so callers must not assume CPU-only lookup is sufficient.
