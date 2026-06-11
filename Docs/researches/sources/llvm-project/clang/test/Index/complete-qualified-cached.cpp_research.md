# Research: sources/llvm-project/clang/test/Index/complete-qualified-cached.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-qualified-cached.cpp`
Purpose: cached and uncached completion regression for qualified-name contexts at start-of-line versus after `Class::`. Study note: it specifically guards lookup-state transitions so unrelated namespace names remain visible only before the qualifier is established.
