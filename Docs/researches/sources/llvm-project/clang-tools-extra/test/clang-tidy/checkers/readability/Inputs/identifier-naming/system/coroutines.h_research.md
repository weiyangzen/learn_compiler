# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/Inputs/identifier-naming/system/coroutines.h
## Purpose
This source is a clang-tidy test asset for `readability-identifier-naming`. It provides fixture declarations used by identifier-naming tests to distinguish user headers, system headers, global style files, symlinked headers, and coroutine support stubs. This coroutine variant verifies the checker around coroutine parameter and promise machinery. The file has 32 source lines, 0 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `readability-identifier-naming`
- Key classes/structs: `struct coroutine_traits {`, `struct coroutine_handle {`, `struct never_suspend {`, `struct task {`, `struct promise_type {`
- Representative functions: `from_address`, `await_ready`, `await_suspend`, `await_resume`, `get_return_object`, `initial_suspend`, `final_suspend`, `return_void`, `unhandled_exception`
- Preprocessor entries: `#pragma once`
Representative declarations and stubs used by the matcher include:
- `#pragma once`
- `namespace std {`
- `template <typename ret_t, typename... args_t>`
- `using promise_type = typename ret_t::promise_type;`
- `template <class promise_t>`
- `static constexpr coroutine_handle from_address(void *addr) noexcept { return {}; };`
- `bool await_ready() noexcept { return false; }`
- `template <typename coro_t>`

## Control Flow
The file is a fixture, so control flow is limited to preprocessing and declaration parsing when included by a clang-tidy lit test.

## Dependencies
- This file depends on the driver test that places its directory on an include path or system include path.
- Semantically depends on readability-check matcher configuration and fixture include behavior.

## Integration Points
This file integrates as a test fixture under `clang-tools-extra/test/clang-tidy/checkers`. It is reached through include search paths configured by nearby driver tests, so its path and basename are part of the tested behavior.
It is consumed by identifier-naming tests to exercise style configuration, ignored main-like functions, system-header filtering, or symlink path handling.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. Because this is an input file, adding realistic library content can accidentally change which includes or declarations the driver observes.

## Test/Build Signals
- Standalone lit test: no; it is validated indirectly when included by its driver test.
- Language mode is C++ or header parsing under the driver command.
