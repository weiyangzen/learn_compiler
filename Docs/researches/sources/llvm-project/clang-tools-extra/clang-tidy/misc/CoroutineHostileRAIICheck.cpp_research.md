# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/CoroutineHostileRAIICheck.cpp

## Purpose
Implements `misc-coroutine-hostile-raii`, warning when scoped-lockable or configured RAII objects may live across a coroutine suspension point.

## Important APIs/Data Structures
The file defines `forEachPrevStmt`, a custom matcher that walks from a suspension expression up through parent compound statements and applies a matcher to preceding siblings. It also defines `awaitable` for `co_await` operands, `typeWithNameIn`, and `functionWithNameIn`. Options are `RAIITypesList`, `AllowedAwaitablesList`, and `AllowedCallees`.

## Control Flow
The constructor parses semicolon-separated option lists. `registerMatchers` matches `co_await` and `co_yield`; unsafe `co_await` operands are filtered unless their awaited type or direct callee is allowed. For each suspension, preceding declarations of scoped-lockable variables or configured RAII types are bound. `check` emits a primary warning at the variable and a note at the suspension point.

## Dependencies
Uses clang AST matchers, pre-existing attributes such as `attr::ScopedLockable`, coroutine AST nodes, and options utilities.

## Integration Points
Registered as `misc-coroutine-hostile-raii`; supports clang-tidy options and requires C++20. Traversal kind is `TK_AsIs`, preserving coroutine AST shape.

## Risks
The sibling/parent walk is syntactic and may miss lifetime-ending constructs or over-report objects whose lifetime does not actually cross suspension. Allow lists are name-based, so aliases and wrappers may need explicit configuration.

## Test/Build Signals
Tests should cover `co_await`, `co_yield`, scoped lockable attributes, configured RAII types, allowed awaitables/callees, nested compound statements, and diagnostic note placement.
