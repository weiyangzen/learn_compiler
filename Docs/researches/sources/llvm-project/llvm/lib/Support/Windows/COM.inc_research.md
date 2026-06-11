# Research: sources/llvm-project/llvm/lib/Support/Windows/COM.inc

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/COM.inc`
- Purpose: Windows-only COM initialization RAII support.
- Important symbols/config: `InitializeCOMRAII` builds `CoInitializeEx` flags from `COMThreadingMode` and `SpeedOverMemory`; destructor calls `CoUninitialize`.
- Dependencies/integration/risks/study notes: direct dependency on `<objbase.h>`; visible risk is that constructor ignores `CoInitializeEx`’s return value and destructor always uninitializes, so callers rely on COM’s own balancing rules.
