# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/unordered_set/instantiation_neg.cc

## Purpose
This file is a libstdc++ testsuite case for `unordered_set` focused on negative instantiation constraint. It structures the check around `test01`, with `main` acting as the driver when execution is required. Its main purpose is to prove that libstdc++ rejects a forbidden configuration with the expected diagnostic.

## Important APIs/Data Structures
- Locally declared helpers and types: alias `traits` = `std::__detail::_Hashtable_traits<false, true, true>`; alias `hashtable` = `std::__uset_hashtable<int, hash_without_noexcept,
					  std::equal_to<int>,
					  std::allocator<int>, traits>`; declared type `hash_without_noexcept`.

## Control Flow
- The test logic is organized into `test01` and then dispatched from `main` when the case is runnable.
- Control flow intentionally reaches an ill-formed declaration/instantiation so the compiler emits the expected error at the point of use.

## Dependencies
- `<unordered_set>`: standard unordered_set/unordered_multiset container APIs.
- Namespace `std::__detail` appears directly, indicating dependence on libstdc++ internal hashtable/hash-policy implementation details under test.

## Integration Points
- The file plugs into GCC’s DejaGNU-driven libstdc++ testsuite as a single-case regression for `unordered_set`.
- It reaches into `std::__detail`, tying the test directly to libstdc++ hashtable internals instead of only the public container facade.

## Risks
- Negative tests are brittle against wording or placement changes in diagnostics and can fail spuriously when implementation details of error reporting move.
- Because it targets internal `std::__detail` interfaces, any refactor of private hash-policy machinery can invalidate the test without a user-visible regression.

## Test/Build Signals
- DejaGNU marks this as a compile-only test, so the signal is successful compilation or an expected diagnostic rather than runtime behavior.
- The file is negative/diagnostic-oriented: failure to compile or a debug assertion is the intended success mode.
- `dg-require-normal-mode` prevents the case from running under debug mode, usually because the scenario targets normal-mode constraints or diagnostics.
- The source explicitly targets `c++11`, so language-version support is part of the acceptance signal.
