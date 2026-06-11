# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/CallSiteInfo.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/CallSiteInfo.cpp`
- Purpose: encodes/decodes GSYM call-site metadata and loads extra call-site annotations from YAML.
- Important symbols: `CallSiteInfo::{encode,decode}`, `CallSiteInfoCollection::{encode,decode}`, YAML mapping structs/traits, and `CallSiteInfoLoader::{loadYAML,buildFunctionMap,processYAMLFunctions}`.
- Dependencies: `FileWriter`, `GsymDataExtractor`, `FunctionInfo`, `GsymCreator`, LLVM YAML I/O, `StringMap`, and interleaved output helpers.
- Integration role: extends `FunctionInfo` with per-callsite relative return offsets, regex-based callee matching, and simple flags.
- Risks: YAML loading is strict and stops on the first unknown function or flag. The loader prefers the first function name encountered, intentionally favoring dSYM-sourced symbols over symbol-table entries.
- Study notes: binary encoding stores string-table offsets, not inline strings; YAML `return_offset` is already treated as relative and copied directly.
