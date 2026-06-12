# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime/types.verify.cpp

## Purpose
negative compile test for invalid `std::chrono::zoned_time` template arguments and constraints. Source comments/directives identify: `UNSUPPORTED: c++03, c++11, c++14, c++17` `UNSUPPORTED: no-filesystem, no-localization, no-tzdb` `XFAIL: libcpp-has-no-experimental-tzdb` `XFAIL: availability-tzdb-missing` `<chrono>`.

## Important APIs/Data Structures
The important surface in this file is `time_zone`, `zoned_time`. Local declarations include helper functions none, helper types none, and aliases none. These are used as conformance probes rather than production implementation entry points.

## Control Flow
The file is expected to fail compilation: declarations intentionally instantiate invalid forms and the `expected-error` comments define the success condition for the verifier.

## Dependencies
standard/library includes: `<chrono>` lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`

## Integration Points
This file integrates with `libc++ chrono tzdb conformance suite`, `Clang verify diagnostics through libc++ test runner`. It contributes one narrow conformance signal to the surrounding libc++ test hierarchy at `sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime`.

## Risks
Risks center on constrained overload selection and preserving the standard-specified observable behavior under both compile-time and runtime test modes.

## Test/Build Signals
lit gating: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`; expected failing diagnostics are the pass condition; 0 `static_assert` checks and 0 runtime/assert-macro checks detected in the source.
