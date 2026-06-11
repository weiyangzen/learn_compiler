# Research: sources/llvm-project/clang/test/Driver/darwin-sdk-version.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-sdk-version.c`
Purpose: verifies macOS `-target-sdk-version` extraction from SDKSettings, fallback inference from SDK path names, deployment-target inference from SDK JSON, and warning on broken/unparseable JSON. Dependencies include temp SDK dirs and edited JSON. Role: SDK metadata ingestion contract. Risk: parser errors or path-based fallback logic can change diagnostics and inferred versions.
