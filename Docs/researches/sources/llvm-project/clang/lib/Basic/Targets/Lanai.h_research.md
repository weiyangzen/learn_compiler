# Research: sources/llvm-project/clang/lib/Basic/Targets/Lanai.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/Lanai.h`
- Purpose: Declares the Lanai target-info with fixed CPU enum state and minimal target hooks.
- Important symbols/config: constructor resets data layout, sets `RegParmMax = 4`, defaults CPU to `CK_V11`, and forces `MinGlobalAlign = 32` as a temporary compatibility measure; builtins are empty, asm constraints unsupported, va-list is `VoidPtrBuiltinVaList`.
- Dependencies/integration: integrates with Clang mostly through macro emission and register naming; no external parser is used for CPU names.
- Risks: the comment on `MinGlobalAlign` marks it as a workaround, so consumers should not over-interpret it as stable ABI design; unsupported asm constraints mean inline asm coverage is minimal.
- Study notes: the header shows Lanai support is intentionally narrow and firmware-oriented rather than feature-rich.
