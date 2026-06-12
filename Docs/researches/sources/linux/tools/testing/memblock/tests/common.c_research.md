# Research: sources/linux/tools/testing/memblock/tests/common.c

## Purpose
This file implements the shared harness for memblock self-tests: fake physical memory allocation, memblock state reset, NUMA layout setup, command-line parsing, verbose result reporting, and nested test prefixes.

## Important APIs/data structures
- `reset_memblock_regions()` clears memory and reserved region arrays and restores counters/capacities.
- `reset_memblock_attributes()` restores memblock names, top-down mode, and allocation limit.
- `setup_memblock()` installs one fake memory region and fills backing memory.
- `setup_numa_memblock()` splits the fake memory into `NUMA_NODES` nodes using basis-point fractions and hotplug flags.
- `dummy_physical_memory_init()`, `dummy_physical_memory_cleanup()`, and `dummy_physical_memory_base()` manage the malloc-backed fake physical memory.
- `parse_args()` handles `--help`, `--movable-node`, and `--verbose`.
- `test_fail()`, `test_pass()`, `test_print()`, and prefix helpers implement optional kselftest-style output.

## Control flow
The top-level test program calls `parse_args()`, initializes dummy memory through suite runners, and each scenario calls `setup_memblock()` or `setup_numa_memblock()`. Assertion macros in `common.h` call `test_fail()` before aborting via `assert()`. Verbose output is gated by the file-local `verbose` flag and assembled from the prefix stack.

## Dependencies
The file depends on `common.h`, libc allocation/string/getopt facilities, Linux memblock and memory-hotplug headers, `BUILD_BUG_ON`, and kselftest result helpers. It also exports the global `movable_node_enabled` used by the `movable_node_is_enabled()` test stub.

## Integration points
All listed memblock test suites rely on this harness for reproducible memory state, result reporting, and top-down/bottom-up execution wrappers. `setup_numa_memblock()` integrates command-line `--movable-node` behavior into NUMA allocation tests by choosing hotplug flags.

## Risks
The fake physical memory model casts malloc pointers to `phys_addr_t`, so it is suitable for this userspace-style test harness but not for real physical addresses. `reset_memblock_regions()` clears only currently counted regions before resetting counts, so corrupted counters could affect cleanup. Prefix depth is capped at `PREFIXES_MAX` and enforced with `assert()`.

## Test/build signals
Build success confirms userspace test stubs and kernel headers cooperate. Runtime signals include assertion failures, verbose kselftest pass/fail lines, command-line usage output for invalid options, and altered allocation behavior under `--movable-node`.
