# Research: sources/llvm-project/clang/test/Analysis/scan-build/rebuild_index/report-2.html

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/scan-build/rebuild_index/report-2.html`
Purpose: second metadata fixture for scan-build index rebuild tests. It broadens coverage with different values, especially `BUGPATHLENGTH 2` and different file/category/type descriptors.

Important symbols/configuration: same comment schema as report 1, with `bug2`, `file2`, `cat2`, `desc2`, `func2`. The structure is identical to validate parser consistency across multiple reports.

Dependencies/integration role: used alongside the other report HTML files to test aggregation/index reconstruction across several reports. It is part of reporting infrastructure, not analysis.

Risks/study notes: any parser change around metadata extraction should be tested against all three fixtures.
