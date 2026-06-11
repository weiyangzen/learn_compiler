# Research: sources/llvm-project/clang/test/Lexer/coroutines.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/coroutines.cpp`
Purpose: keyword-recognition test for coroutine tokens. Important symbols/config: `CORO_KEYWORD(NAME)` maps to `_Static_assert(__is_identifier(NAME))` or its negation depending on `CORO`, then checks `co_await`, `co_return`, `co_yield`. Dependencies/integration: validates lexer keyword tables change with `-std=c++20`. Risks/study notes: intentionally minimal; no coroutine semantics beyond token classification.
