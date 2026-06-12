# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/debug/shrink_to_fit.cc

## Purpose
This debug-mode runtime test checks that `__gnu_debug::string::shrink_to_fit` invalidates iterators strongly enough for the debug wrapper to catch subsequent misuse. It is a container-debugging regression test rather than a normal string algorithm test.

## Important APIs/Data Structures
Important APIs are __gnu_debug::string, reserve, push_back, shrink_to_fit, iterator invalidation. Key data structures are __gnu_debug::string, saved iterator. Local test entry points and scaffolding are test01, main.

## Control Flow
test01, main create a short debug string, capture an iterator, call `shrink_to_fit`, and then dereference the stale iterator so the debug wrapper can diagnose invalidation.

## Dependencies
Direct dependencies are <debug/string>. The debug string wrapper is the critical dependency because the test is about checked iterator invalidation, not release-mode behavior.

## Integration Points
The file exercises libstdc++ debug-mode instrumentation rather than the release container alone, making it part of the checked-iterator integration surface.

## Risks
The file is marked expected-fail in the testsuite metadata, so it is useful as a behavioral signal but weaker as a hard regression gate.

## Test/Build Signals
The primary signal is a clean `run` result under c++11: `main` must complete with all `VERIFY` checks satisfied and no unexpected exception or debug failure outside the behavior being targeted.
