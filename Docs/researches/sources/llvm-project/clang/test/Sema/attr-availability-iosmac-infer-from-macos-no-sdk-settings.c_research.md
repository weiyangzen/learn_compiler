# Research: sources/llvm-project/clang/test/Sema/attr-availability-iosmac-infer-from-macos-no-sdk-settings.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-iosmac-infer-from-macos-no-sdk-settings.c`
Purpose: verifies macOS availability cannot be remapped for Mac Catalyst without a valid SDK settings file. Important symbols are `f0` and `f1`. Dependency is Mac Catalyst triple without `-isysroot`. Integration role: guards against silent incorrect inference when version-map metadata is unavailable. Risk/study note: only one declaration warns; the other is accepted because no problematic remap is needed.
