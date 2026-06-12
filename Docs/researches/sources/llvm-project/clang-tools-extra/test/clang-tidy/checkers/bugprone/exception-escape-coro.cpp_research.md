# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/exception-escape-coro.cpp

## Purpose
This large C++20 regression test verifies `bugprone-exception-escape` for coroutine functions and coroutine lambdas.

## Important APIs/Data Structures
The file defines minimal `std::coroutine_traits`, `coroutine_handle`, `suspend_always`, and `suspend_never`. Template `Task` and `Promise` encode booleans controlling throws in task construction, promise construction, `initial_suspend`, `get_return_object`, `unhandled_exception`, and rethrow behavior. `Evil` has a throwing destructor.

## Control Flow
Namespaces split coverage by coroutine spelling: functions and lambdas, each with `co_return`, `co_yield`, and `co_await`. For each spelling, pairs of `ShouldNotDiag` and `ShouldDiag` variants test noexcept functions, explicit body throws, destructor throws, and throws from coroutine machinery.

## Dependencies
It uses `%check_clang_tidy` in C++20-or-later mode with exceptions and `-Wno-error=return-type`. Coroutine support is modeled locally rather than through standard headers.

## Integration Points
The file exercises exception escape through compiler-generated coroutine calls, promise lifecycle methods, return object construction, lambda `operator()`, `co_await` calls, `unhandled_exception`, and destructor cleanup.

## Risks
Coroutine lowering is complex and line-sensitive. The checker must distinguish exceptions absorbed by coroutine `unhandled_exception` from exceptions escaping `noexcept` coroutine entry points, and expected call-frame notes are tied to fixture line numbers.

## Test/Build Signals
The `RUN` line invokes `bugprone-exception-escape`. Expected diagnostics include warning sites on `noexcept` coroutine functions/lambdas and frame notes for task, promise, suspend, return-object, destructor, and body-throw sources.
