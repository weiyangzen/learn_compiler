# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-local-vars.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-local-vars.cpp`
Purpose: main `alpha.webkit.UncountedLocalVarsChecker` suite for raw counted-pointer locals and aliases through guardians, casts, assignments, control-flow initializers, recursive functions, virtual-return helpers, and singleton exceptions.  
Key symbols/deps: `RefPtr`, `Ref`, `releaseNonNull`, `leakRef`, `std::exchange`, `Consumer`, `provide_ref_cntbl`; integration role is path-sensitive invalidation of guardian-derived locals, with many cases intentionally showing false-negative/false-positive boundaries in comments.
