# Research: sources/llvm-project/clang/test/Analysis/inlining/InlineObjCInstanceMethod.h

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/InlineObjCInstanceMethod.h`
Purpose: synthetic Objective-C public header describing methods that should be treated as externally visible and potentially overridden, limiting inlining/devirtualization aggressiveness. Important symbols are `NSObject`, `PublicClass`, `PublicSubClass`, `PublicParent`, and `PublicSubClass2`, including properties and overridable instance methods like `getZeroPublic` and `getZeroOverridden`. Dependencies are Objective-C runtime-ish type declarations in-header only. Study note: this header exists to shape visibility assumptions for separate tests; externally visible Objective-C methods are a precision vs. soundness boundary.
