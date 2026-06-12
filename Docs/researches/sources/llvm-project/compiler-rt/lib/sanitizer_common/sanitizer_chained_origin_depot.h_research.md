# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_chained_origin_depot.h

## Purpose

This header declares `ChainedOriginDepot`, the public C++ wrapper around storage for chained origin IDs. It hides the depot implementation while exposing insertion, lookup, statistics, fork locking, and test cleanup.

## Important APIs/Data Structures

`ChainedOriginDepot` has a default constructor, `GetStats`, `Put`, `Get`, `LockBeforeFork`, `UnlockAfterFork`, and `TestOnlyUnmap`. Copy construction and assignment are deleted. `Put` stores a pair of StackDepot ID and previous chain ID; `Get` returns the current stack ID and writes the previous chain ID through an output pointer.

## Control Flow

The header only declares behavior. The implementation delegates to a static `StackDepotBase` in `sanitizer_chained_origin_depot.cpp`.

## Dependencies

It includes `sanitizer_common.h` for `u32`, `StackDepotStats`, and common sanitizer definitions.

## Integration Points

Origin-tracking sanitizer code uses this class to maintain compact chains of provenance. The fork-lock API integrates with global sanitizer fork handling, and `GetStats` can be used by diagnostics or tests.

## Risks

The API relies on raw `u32` IDs and an output pointer for `Get`, so callers must validate ID lifetimes and non-null outputs. Since the class wraps process-global storage, multiple instances do not represent independent depots.

## Test/Build Signals

Relevant signals are successful builds of sanitizer runtimes with origin tracking, tests covering insertion and retrieval of chained origins, duplicate canonicalization tests through the implementation, and fork/test-only-unmap coverage.
