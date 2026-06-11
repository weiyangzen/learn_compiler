# Research: sources/llvm-project/clang/test/Index/getcursor-pp-pch.c.h

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/getcursor-pp-pch.c.h`
Macro-only header fixture defining `OBSCURE(X)` and empty `DECORATION`, then expanding both in free-standing form. Its role is to provide PP definitions and expansions that the companion `.c` file queries through cursor-at tests. Risk is low; this is a preprocessing-record fixture, not an AST declaration test.
