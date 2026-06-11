# Research: sources/llvm-project/clang/test/APINotes/versioned-multi.c

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/versioned-multi.c`
- Purpose: verifies versioned APINotes selection for multiple typedef rename families across unversioned, Swift 3, 4, and 5 module builds.
- Important symbols/config: separate module caches per version; `ast-print` on built PCM; `CHECK` compares emitted `swift_name` attributes for `MultiVersionedTypedef*` groups.
- Dependencies/integration: imports `VersionedKit.h`.
- Risks/study notes: this is a direct reference for APINotes version-resolution semantics and fallback-to-header behavior.
