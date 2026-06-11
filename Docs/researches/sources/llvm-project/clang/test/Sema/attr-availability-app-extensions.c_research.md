# Research: sources/llvm-project/clang/test/Sema/attr-availability-app-extensions.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-app-extensions.c`
Purpose: checks app-extension availability spellings and enforcement under `-fapplication-extension` for macOS/iOS/tvOS. Important symbols are `f0/f1/f2` and `test()`, with both lower-case and camel-case platform names gated by `__has_feature(attribute_availability_app_extension)`. Dependencies are app-extension deployment mode and Apple platform availability handling. Integration role: ensures “not available on app extension” APIs are rejected distinctly from ordinary OS unavailability. Risks/study notes: `f1` uses plain OS availability as a control case.
