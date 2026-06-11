# Research: sources/llvm-project/clang/test/Analysis/scan-build/rebuild_index/subdirectory/report-3.html

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/scan-build/rebuild_index/subdirectory/report-3.html`
Purpose: third scan-build report metadata fixture, placed in a subdirectory to test recursive index rebuilding. Its content mirrors the same comment-based schema with distinct values.

Important symbols/configuration: `BUGTYPE bug3`, `BUGFILE file3`, `BUGPATHLENGTH 3`, `BUGLINE 3`, `BUGCATEGORY cat3`, `BUGDESC desc3`, `FUNCTIONNAME func3`. Directory placement is likely as important as the metadata itself.

Dependencies/integration role: validates that report index rebuilding discovers reports outside the top-level directory. This supports scan-build HTML-report tooling rather than analyzer semantics.

Risks/study notes: recursive traversal behavior can be silently broken if callers assume a flat directory layout; this fixture exists to catch that.
