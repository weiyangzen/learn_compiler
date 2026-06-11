# Research: sources/llvm-project/clang/unittests/Basic/SanitizersTest.cpp

Source group: `group-006115-76845136860c`
Grouped report: `Docs/researches/groups/group-006115-76845136860c_research.md`

## `sources/llvm-project/clang/unittests/Basic/SanitizersTest.cpp`
- Purpose: verifies serialization of `SanitizerSet` back to command-line-style names.
- Important symbols: `parseSanitizerValue`, `SanitizerSet::set`, `serializeSanitizerSet`; uses gmock `Contains`/`Not`.
- Dependencies/integration: tests Basic sanitizer metadata only.
- Risks/study notes: explicitly asserts that individual nullability sanitizers do not collapse into the umbrella `"nullability"` group during serialization.
