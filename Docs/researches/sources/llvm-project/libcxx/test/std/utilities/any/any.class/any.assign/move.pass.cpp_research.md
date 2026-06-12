# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.class/any.assign/move.pass.cpp

## Purpose
validates `std::any` move assignment and post-move state handling for contained objects. Source comments/directives identify: `UNSUPPORTED: c++03, c++11, c++14` `<any>` `any& operator=(any &&);` `Test move assignment.`.

## Important APIs/Data Structures
The important surface in this file is `any`, `operator=`, `has_value`. Local declarations include helper functions `test_move_assign`, `test_move_assign_empty`, `test_move_assign_noexcept`, helper types none, and aliases none. These are used as conformance probes rather than production implementation entry points.

## Control Flow
helper functions `test_move_assign`, `test_move_assign_empty`, `test_move_assign_noexcept` set up focused scenarios before `main` calls them; `main` executes assertion blocks and returns zero on success; 20 runtime/assert macro checks validate observable values.

## Dependencies
standard/library includes: `<any>`, `<cassert>`, `"any_helpers.h"`, `"test_macros.h"` test support headers: `any_helpers.h`, `test_macros.h` lit directives: `UNSUPPORTED: c++03, c++11, c++14`

## Integration Points
This file integrates with `libc++ `std::any` conformance suite`, `any object-lifetime and allocation instrumentation helpers`. It contributes one narrow conformance signal to the surrounding libc++ test hierarchy at `sources/llvm-project/libcxx/test/std/utilities/any/any.class/any.assign`.

## Risks
The important risks are object lifetime accounting, small-object versus heap storage differences, strong exception safety, self-assignment behavior, and SFINAE accidentally selecting the wrong assignment overload.

## Test/Build Signals
lit gating: `UNSUPPORTED: c++03, c++11, c++14`; runtime `.pass.cpp` executable with assertions; 0 `static_assert` checks and 20 runtime/assert-macro checks detected in the source.
