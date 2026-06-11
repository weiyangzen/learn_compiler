# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCSuperDeallocChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCSuperDeallocChecker.cpp`
- Purpose: checker for use-after-`[super dealloc]` and repeated `[super dealloc]` in manual retain/release Objective-C code.
- Important state: `CalledSuperDealloc` set records receiver symbols already deallocated; `SuperDeallocBRVisitor` adds a path note at the original dealloc call.
- Key symbols: `isSuperDeallocMessage()`, `checkPostObjCMessage()`, `checkPreObjCMessage()`, `checkPreCall()`, `checkLocation()`, `reportUseAfterDealloc()`, `diagnoseCallArguments()`.
- Integration role: post-message marks `self` deallocated after `[super dealloc]`; later messages, calls, or ivar loads on the same symbol trigger sink diagnostics.
- Risks: matching is selector/receiver-kind based and specific to `super dealloc`; does not appear gated on ARC/MRR mode in this file, so mode filtering likely happens elsewhere or via checker enablement policy.
- Study notes: `checkLocation()` climbs subregions to recover ivar-specific context for better messages.
