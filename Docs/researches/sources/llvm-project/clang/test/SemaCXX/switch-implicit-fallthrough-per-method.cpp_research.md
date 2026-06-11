# Research: sources/llvm-project/clang/test/SemaCXX/switch-implicit-fallthrough-per-method.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/switch-implicit-fallthrough-per-method.cpp`
Purpose: tests opt-in fallthrough analysis under `-Wimplicit-fallthrough-per-function`. Important symbols: `fallthrough`, `fallthrough2`, and `unscoped`; only methods containing an annotation should receive warnings for other unannotated fallthroughs. Dependencies/integration: verifies per-function state tracking and support for both `[[fallthrough]]` and `[[clang::fallthrough]]`. Risks/study notes: distinct from global warning mode; easy place for analyzer state bugs.
