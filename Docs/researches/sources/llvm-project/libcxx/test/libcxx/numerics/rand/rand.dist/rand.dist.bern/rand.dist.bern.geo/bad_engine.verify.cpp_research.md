# Research: sources/llvm-project/libcxx/test/libcxx/numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.geo/bad_engine.verify.cpp

## Purpose

This file is a negative compile verification test covering the `bern geo` random distribution's constraints on unusable generator types. It is intentionally scoped to the local libc++ test behavior encoded in this source and its immediate test harness usage.

## Important APIs/Data Structures

Included interfaces are `random`. Local functions include `test`. Local helper types include `Int`, `G`. The file uses clang verify comments as the diagnostic-checking API.

## Control Flow

The test defines a deliberately invalid engine type, instantiates the target distribution with that engine in `test`, and relies on verify comments to require libc++ static assertions during template instantiation.

## Dependencies

The file depends on direct includes `random`.

## Integration Points

As a negative compile verification test, this source integrates with the libc++ lit suite under `numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.geo`. It protects the implementation-facing contract for this library area rather than serving as a public header itself.

## Risks

Key risks are lit feature gates can hide regressions or produce target-specific expectations; diagnostic spelling and instantiation depth are compiler-sensitive; small changes in distribution constraints can change the number or location of static assertions.

## Test/Build Signals

Build/test signals are 1 expected errors. `UNSUPPORTED`: c++03 `ADDITIONAL_COMPILE_FLAGS`: -Wno-sign-compare -Wno-shift-count-negative A passing signal is the lit result matching these local assertions, diagnostics, and feature restrictions.
