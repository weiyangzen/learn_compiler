# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/coroutine-hostile-raii.cpp

## Purpose
This regression test validates misc-coroutine-hostile-raii warnings when configured lock-like RAII objects remain live across coroutine suspension points.

## Important APIs/Data Structures
- Checker under test: `misc-coroutine-hostile-raii`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `std`, `absl`, `safe`, `my`, `other`.
- Types modeled: `coroutine_traits`, `coroutine_handle`, `suspend_always`, `ReturnObject`, `promise_type`, `SCOPED_LOCKABLE`, `awaitable`, `Obj`, `transformable`, `unsafe_awaitable`, `UseTransformAwaitable`, `T`.
- Macros modeled: `SCOPED_LOCKABLE`.
- Callable declarations/examples include: `operator`, `resume`, `destroy`, `done`, `bool`, `from_promise`, `get_return_object`, `initial_suspend`, `unhandled_exception`, `yield_value`, `BasicWarning`, `BasicNoWarning`.
- Expected diagnostics are encoded with 19 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:15: warning: 'mtx' holds a lock across a suspension point of coroutine and could be unlocked by a different thread [misc-coroutine-hostile-raii]`
- `CHECK-MESSAGES: :[[@LINE-1]]:5: note: suspension point is here`
- `CHECK-MESSAGES: :[[@LINE-1]]:17: warning: 'a' holds a lock across a suspension point of coroutine and could be unlocked by a different thread [misc-coroutine-hostile-raii]`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The coroutine examples create RAII objects, reach suspension points, and test whether live locks are reported at the correct locations.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-std=c++20-or-later`, `-config`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `misc-coroutine-hostile-raii`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Note output is part of the integration contract, usually tying a warning to a declaration or source expression.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.
- Coroutine coverage depends on C++20 parsing and the hand-written coroutine support model in the file.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy -std=c++20-or-later %s misc-coroutine-hostile-raii %t \` `-config="{CheckOptions: {\` plus 4 more `RUN` line(s).
- FileCheck signal includes 19 diagnostic marker(s), 8 note-related marker(s).
- Local size signal: 254 source line(s).
