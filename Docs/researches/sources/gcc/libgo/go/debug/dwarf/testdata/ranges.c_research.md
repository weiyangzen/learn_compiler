# Research: sources/gcc/libgo/go/debug/dwarf/testdata/ranges.c

## Purpose
This fixture is built to provoke DWARF range-list generation by using optimization flags that split hot and cold code paths. It helps `debug/dwarf` verify that a compilation unit or function can map to multiple non-contiguous address ranges.

## Important APIs/Data Structures
Global array `arr[10000]` and string pointers `hot` and `cold` provide enough workload for the compiler to separate paths. The important API is `fn(int path)`, marked `noinline`, which chooses one of two large loops.

## Control Flow
`main` calls `fn(argc)`. Inside `fn`, an `if` selects between filling `arr` with `hot` or `cold`, and the annotated build comment suggests using `-freorder-blocks-and-partition` so the compiler may emit separate hot and cold regions.

## Dependencies
It depends on GCC optimization and DWARF generation behavior more than on libraries. No headers are needed because the code uses only built-in language constructs.

## Integration Points
The resulting executable or object feeds `debug/dwarf` tests that parse `DW_AT_ranges` or equivalent address-range data. It is valuable for validating that address lookups work when code is physically split by optimization.

## Risks
Range emission is toolchain- and flag-sensitive, so changing compiler version or optimization settings can collapse the intended split. Because the test relies on generated layout rather than explicit source annotations, it is more fragile than simple type fixtures.

## Test/Build Signals
The leading build comment explicitly calls out `-g -O2 -freorder-blocks-and-partition`, which is the strongest clue that non-contiguous code ranges are the target behavior. The large dual loops exist mainly to give the optimizer enough material to partition.
