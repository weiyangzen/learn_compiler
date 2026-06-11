# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/CallSiteInfo.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/CallSiteInfo.h`
Declares GSYM call-site metadata used to associate return offsets with regex-constrained call targets. Important pieces are `CallSiteInfo` (`ReturnOffset`, `MatchRegex`, bitmask `Flags`), `CallSiteInfoCollection`, YAML-loading support via `CallSiteInfoLoader`, and binary `encode`/`decode` methods. Dependencies include `GsymTypes`, `BitmaskEnum`, `StringMap`, `Error`, and forward-declared `GsymCreator`/`FunctionInfo`; integration is twofold: serialization into GSYM and population from YAML or DWARF-derived sources. Risks/study notes: regexes are stored as string-table offsets, so correctness depends on string-table lifecycle and consistent function-name mapping during YAML import.
