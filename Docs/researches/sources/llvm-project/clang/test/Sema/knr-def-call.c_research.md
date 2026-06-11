# Research: sources/llvm-project/clang/test/Sema/knr-def-call.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/knr-def-call.c`
Purpose: K&R function-definition regression for call arity, prototype mismatch warnings, builtin interaction (`rindex`), attributes, and C23 deprecation messaging. Important symbols/config: multiple old-style definitions, promoted-type incompatibility warnings, `proto(float)`/`proto(x)`, and `__attribute__((cdecl))`; integration role is old-style function semantics and call checking; risk/study note: many diagnostics are about promotions differing from earlier prototypes, not just deprecated syntax.
