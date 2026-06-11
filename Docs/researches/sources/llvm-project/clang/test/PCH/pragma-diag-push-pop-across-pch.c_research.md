# Research: sources/llvm-project/clang/test/PCH/pragma-diag-push-pop-across-pch.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-diag-push-pop-across-pch.c`
Purpose: ensures a `#pragma clang diagnostic push` from a PCH can be balanced by `pop` in the main source file. The only code is a top-level `#pragma clang diagnostic pop` and trivial `main()`, so success means the push stack carried across AST-file boundaries. Risk is diagnostic-state stack underflow or reset at PCH load.
