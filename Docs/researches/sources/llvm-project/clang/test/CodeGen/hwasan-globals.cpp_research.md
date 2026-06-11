# Research: sources/llvm-project/clang/test/CodeGen/hwasan-globals.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hwasan-globals.cpp`
Purpose: tests HWASan instrumentation and opt-out behavior for globals, static locals, string literals, attributes, and ignorelists. Symbols are globals `global`, `attributed_global`, `disable_instrumentation_global`, `ignorelisted_global`, `external_global`, plus `func` and included `extra_global` from the extra source. Dependencies are AArch64 Android HWASan instrumentation, `no_sanitize("hwaddress")`, `disable_sanitizer_instrumentation`, and ignorelist processing. Integration role is sanitizer metadata correctness; risks are over-instrumenting ignored objects or failing to create the shadow/tag companions for normal globals.
