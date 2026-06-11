# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCExpr.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCExpr.cpp`
- **Purpose / symbols:** Minimal implementation file for `AArch64AuthMCExpr::create`, allocating the authenticated-expression node in `MCContext`.
- **Dependencies / integration:** Depends on the declaration in `AArch64MCAsmInfo.h` and MC arena allocation semantics. This is the construction point used by target streamers when emitting authenticated pointer values.
- **Risks / study notes:** Small file, but it is the sole factory for this expression type in the visible subset. Study it together with `AArch64AuthMCExpr::print` and Mach-O authenticated relocation handling to understand end-to-end PAC metadata flow.
