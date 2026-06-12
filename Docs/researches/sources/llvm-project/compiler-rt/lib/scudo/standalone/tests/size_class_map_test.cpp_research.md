# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/size_class_map_test.cpp

## Purpose
This file validates Scudo size-class map definitions, including default, Android, one-class custom, and large-maximum custom maps.

## Important APIs/Data Structures
The helper `testSizeClassMap<SizeClassMap>` calls `scudo::validateMap<SCMap>()` and prints the map on failure. Custom config structures are `OneClassSizeClassConfig` and, when primary64 is available, `LargeMaxSizeClassConfig`, both used with `scudo::FixedSizeClassMap`.

## Control Flow
Each test instantiates the helper for one map type. Validation runs through the map's compile-time and runtime invariants. On failure, `printMap` emits the map for diagnosis.

## Dependencies
The file includes `size_class_map.h` and the unit test shim. `LargeMaxSizeClassMap` is gated by `SCUDO_CAN_USE_PRIMARY64`.

## Integration Points
Size-class maps are central to primary allocation, release tests, and combined allocation thresholds. This file checks map invariants independently before allocator tests rely on them.

## Risks
The file delegates most coverage to `validateMap`, so report quality depends on that helper. Conditional primary64 coverage means extreme max-size behavior is not always tested.

## Test/Build Signals
Passing tests confirm selected size-class maps are internally valid. Failure output from `printMap` is the primary diagnostic signal for map shape regressions.
