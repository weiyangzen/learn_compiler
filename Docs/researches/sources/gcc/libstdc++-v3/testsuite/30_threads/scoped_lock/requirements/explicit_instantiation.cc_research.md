# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/scoped_lock/requirements/explicit_instantiation.cc

## Purpose
Covers compile-time conformance for `std::scoped_lock`, especially typedef exposure and explicit instantiation viability. The source comments highlight: `NB: This file is for testing with NO OTHER INCLUDES.`.

## Important APIs/data structures
Local helper data structures include `scoped_lock`. The translation unit also checks explicit instantiation for `scoped_lock<>`, `scoped_lock<mutex>`, `scoped_lock<recursive_mutex, mutex>`.

## Control flow
There is no runtime path; the translation unit succeeds only if the top-level declarations, `static_assert`s, and template uses compile cleanly.

## Dependencies
Dependencies include the configured gthreads backend, the mutex implementation under test.

## Integration points
Integration points include the DejaGnu testsuite harness and the standard library implementation under test.

## Risks
Primary risks are .

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++17 } }; // { dg-require-gthreads "" }.
