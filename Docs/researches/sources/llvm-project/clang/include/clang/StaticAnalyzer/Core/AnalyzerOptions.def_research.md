# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/AnalyzerOptions.def

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/AnalyzerOptions.def`
- Purpose: Canonical schema for `-analyzer-config` options, including names, types, descriptions, defaults, and options whose defaults depend on high-level analyzer mode.
- Important symbols/configuration: `ANALYZER_OPTION`, `ANALYZER_OPTION_DEPENDS_ON_USER_MODE`. Defines booleans controlling CFG construction, inlining, pruning, Z3 crosscheck, CTU, loop treatment, fix-its, symbolic casts, generated-file suppression, address-space suppression; unsigned thresholds; string modes/paths.
- Dependencies: Must be included after `AnalyzerOptions.h`; comments note `clang/docs/tools/generate_analyzer_options_docs.py` depends on file structure.
- Integration role: Generates fields in `AnalyzerOptions`, known-config validation, and likely docs/accessors elsewhere. It is the single source of truth for non-checker analyzer config.
- Risks: This file mixes semantic defaults and public docs; changing defaults here changes global analyzer behavior. Several option descriptions note deprecation or interaction with other settings, so incorrect edits can create incompatible flag behavior.
- Study notes: `UserMode` is intentionally first because other defaults depend on it; options like `IPAMode` and `MaxNodesPerTopLevelFunction` are mode-sensitive.
