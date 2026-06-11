# Research: sources/llvm-project/llvm/include/llvm/TextAPI/Target.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/Target.h`
Purpose: TextAPI-specific target abstraction that preserves architecture/platform information not fully representable by `llvm::Triple`. Important symbols: `Target`, `create`, `isValid`, string conversion, comparisons ignoring deployment version, and mapping helpers to platform/version/architecture sets. Dependencies: `Error`, `VersionTuple`, `Triple`, `Architecture`, `Platform`. Integration role: canonical per-slice identity shared by symbols, interface files, and record slices. Risks/study notes: equality/ordering intentionally ignore `MinDeployment`, so sets/maps collapse version-distinct targets unless callers use `PlatformVersionSet` helpers separately.
