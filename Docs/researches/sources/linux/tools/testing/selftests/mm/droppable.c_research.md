# Research: sources/linux/tools/testing/selftests/mm/droppable.c

## Purpose
This test validates `MAP_DROPPABLE` behavior by allocating droppable anonymous memory, pressuring memory in a child, and waiting until the kernel drops at least one page from the mapping.

## Important APIs/Data Structures
It uses `mmap()` with `MAP_ANONYMOUS | MAP_DROPPABLE`, a 128 MB allocation, page-size iteration, `fork()`, repeated child `malloc(page_size)` writes, `kill(SIGTERM)`, and kselftest plan/result helpers.

## Control Flow
The parent maps droppable memory, fills it with `A`, verifies sampled pages are nonzero, forks a child that allocates and dirties pages forever, then loops over the droppable mapping until it observes a zeroed page. It terminates the child and reports one passing kselftest result.

## Dependencies
It depends on kernel support for `MAP_DROPPABLE`, sufficient virtual memory, memory pressure behavior that actually drops droppable pages, and kselftest headers.

## Integration Points
Built as `droppable` by the mm Makefile, it directly exercises a newer mmap flag via the public mapping ABI.

## Risks
The test can spin indefinitely if memory pressure does not cause droppable pages to be reclaimed. It uses `assert()` for setup validation, so failures may abort without normal kselftest diagnostics. The child allocation loop can create heavy memory pressure.

## Test/Build Signals
Pass prints `MAP_DROPPABLE: PASS` and exits `KSFT_PASS`. A failed `mmap()`, `fork()`, or initial content assertion aborts the process.
