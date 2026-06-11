# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-analysis-nocfg-disabled.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-analysis-nocfg-disabled.cpp`
- Purpose: confirms that without the stronger dangling analysis warning enabled, only classic return-stack-address diagnostics remain, while owner/pointer lifetime warnings are suppressed.
- Important symbols/config: custom `[[gsl::Owner(int)]] MyIntOwner` and `[[gsl::Pointer(int)]] MyIntPointer`; functions `f`, `g`, `h`.
- Dependencies/integration: uses `-Wno-dangling-gsl -Wreturn-stack-address`; checks separation between traditional stack-address diagnostics and newer lifetime analysis.
- Risks/study notes: useful baseline file for feature gating; `g()` and `h()` are explicitly “No warning, it is disabled.”
