# Research: sources/llvm-project/libc/test/src/__support/HashTable/CMakeLists.txt

## Purpose
This CMake file registers libc hash table support tests for bit masks, grouped control bytes, and table behavior.

## Important APIs/Data Structures
It uses `add_libc_test` to define `bitmask_test`, `table_test`, and `group_test` in `libc-support-tests`. Dependencies include `HashTable.bitmask`, `HashTable.randomness`, `HashTable.table`, `libc.src.search.hsearch`, `libc.src.stdlib.rand`, and stdint proxy headers.

## Control Flow
The file unconditionally adds three tests. `table_test` is marked `UNIT_TEST_ONLY`, while all three are linked to the common support test suite.

## Dependencies
It depends on the libc CMake test infrastructure and the support/hash table implementation targets. `group_test` additionally depends on libc `rand`.

## Integration Points
This is the build entry point that connects Swiss-table-like support internals to the libc test suite. It ensures both metadata-level helpers and full table insertion/iteration are built.

## Risks
There is no feature gating here, so missing hash table or hsearch targets will fail configuration. `UNIT_TEST_ONLY` on `table_test` means it may not run in all build modes.

## Test/Build Signals
Successful configuration should expose the three hash table support tests in `libc-support-tests`.
