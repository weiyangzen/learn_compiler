# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/cons/destructible_debug_neg.cc

## Purpose
Exercises `std::vector` construction, copy/move, allocator, or deduction behavior. PR libstdc++/80553 The file is intentionally ill-formed and relies on expected diagnostics to prove the constraint or overload selection being tested.

## Important APIs/Data Structures
Key surfaced names include `std::vector`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
The file organizes its checks around helper routines such as `test01`, `test02`. `dg-error` annotations mark the exact expression that must be rejected.

## Dependencies
Headers: `<vector>`. Language mode constraints: `c++11`. Harness conditions: `dg-options`, `skip-if`.

## Integration Points
The source plugs directly into the libstdc++ testsuite harness and validates one narrow surface area without extra project-local integration code.

## Risks
Diagnostic matching can become brittle if libstdc++ or the compiler changes wording, line attribution, or the exact instantiation backtrace.

## Test/Build Signals
DejaGnu directives: `{ dg-options "-D_GLIBCXX_DEBUG"`; `{ dg-do compile { target c++11 }`; `{ dg-skip-if "" { *-*-* } { "-D_GLIBCXX_PARALLEL" }`; `{ dg-error "deleted function .*DeletedDtor" "" { target *-*-* } 0`; `{ dg-error "PrivateDtor.* is private" "" { target *-*-* } 0`; `{ dg-error "required from here" "" { target *-*-* } 182`. `VERIFY` count: 0. `static_assert` count: 0. Named test routines: `test01`, `test02`. Primary headers: `<vector>`.
