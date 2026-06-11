# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.framework/Headers/Zippered.h

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.framework/Headers/Zippered.h`
Purpose: public header for a zippered framework testing platform-specific API selection across macOS, iOS, and Mac Catalyst. Important symbols/config: target-dependent `typedef MyType`, `invalidAPI`, availability macro `OS_AVAILABLE`, platform-gated declarations `macOSAPI`, `iOSAPI`, `commonAPI`, `obsoletedMacOSAPI`, and macOS-only `macOSAPI2`. Dependencies: Clang target-environment builtin and availability attributes. Integration: feeds InstallAPI/TAPI with availability and target-variant differences. Risks/study: changes to `__is_target_environment(macabi)` branches or attribute spelling directly alter emitted API sets.
