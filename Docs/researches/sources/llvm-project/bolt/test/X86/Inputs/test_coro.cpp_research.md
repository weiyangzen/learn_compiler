# Research: sources/llvm-project/bolt/test/X86/Inputs/test_coro.cpp

## Purpose
This C++20 input provides a small coroutine-heavy executable for BOLT tests that need real coroutine frame creation, suspend/resume sites, and asynchronous-looking control flow without an external runtime.

## Important APIs/Data Structures
The key data structures are the global `std::queue<std::function<bool()>> task_queue`, `co_sleep` awaiter, `Task::promise_type`, and coroutine functions `foo1` and `foo2`. The awaiter uses `std::coroutine_handle<>` to resume suspended work.

## Control Flow
`main` starts `foo1` and `foo2`, then repeatedly pulls closures from `task_queue`. Each closure checks elapsed time, resumes its coroutine when the delay has passed, and otherwise requeues itself.

## Dependencies
The file depends on C++ coroutine support, `<coroutine>`, `<functional>`, `<queue>`, `<thread>`, `<chrono>` through the used steady clock, and iostream output.

## Integration Points
The file is an input fixture for BOLT X86 tests, likely compiled by nearby lit tests to exercise binary analysis around coroutine-generated functions, suspend points, and resume/destroy entry points.

## Risks
Timing-driven scheduling can be noisy if used for behavioral assertions. Coroutine lowering also depends on compiler, standard library, and C++ mode, so symbol shapes may vary across toolchain changes.

## Test/Build Signals
Useful signals are successful compilation with C++20 coroutine support and an executable that prints alternating `foo1`/`foo2` messages while draining the queue.

