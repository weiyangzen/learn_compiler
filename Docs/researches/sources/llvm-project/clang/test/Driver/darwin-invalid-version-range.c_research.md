# Research: sources/llvm-project/clang/test/Driver/darwin-invalid-version-range.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-invalid-version-range.c`
Purpose: validates rejection of out-of-range iOS deployment versions regardless of source: SDKROOT, `-isysroot`, `-target`, `-mtargetos`, or deployment env var. Important config is the embedded `SDKSettings.json` for a fabricated `iPhoneOS21.0.sdk`. Dependencies: `split-file`, JSON fixture, FileCheck. Role: ensures all deployment-version inference paths share validation. Risk: parser and SDKSettings integration can diverge. Study: the JSON shows which fields driver consults.
