# Research: sources/linux/tools/testing/memblock/tests/common.h

## Purpose
This header defines the shared constants, assertions, tiny data structures, and helper declarations used by all memblock self-test source files.

## Important APIs/data structures
- Constants: `MEM_SIZE`, `PHYS_MEM_SIZE`, `NUMA_NODES`, `INIT_MEMBLOCK_REGIONS`, and `INIT_MEMBLOCK_RESERVED_REGIONS`.
- `enum test_flags` defines `TEST_F_NONE`, `TEST_F_RAW`, and `TEST_F_EXACT`.
- Assertion macros cover equality, inequality, ordering, boolean checks, and memory byte equality/inequality.
- `struct test_memory` wraps the dummy backing allocation; `struct region` represents expected physical intervals.
- Inline helpers include `region_end()`, `test_pass_pop()`, `run_top_down()`, `run_bottom_up()`, and `assert_mem_content()`.
- Function declarations expose harness setup, teardown, argument parsing, result reporting, and prefix management.

## Control flow
Most control flow is through assertion macros and inline wrappers. `run_top_down()` and `run_bottom_up()` set memblock allocation direction, push a prefix, run a callback, and pop the prefix. `assert_mem_content()` checks zeroed memory for normal allocations and nonzero memory for raw allocations.

## Dependencies
The header includes libc `stdlib.h` and `assert.h`, Linux type, seq-file, memblock, size, printk headers, and `kselftest.h`. It assumes kernel-style macros such as `__maybe_unused` are available.

## Integration points
Every listed memblock test file includes this header directly or through a suite-specific header. It is the common contract for fake memory sizing, reporting, assertions, and allocation-mode flags.

## Risks
Assertion macros evaluate their arguments more than once in some cases and abort the process via `assert()`, which is intentional for this harness but unsuitable for reusable library code. Memory byte checks loop with `int` indices, so they assume tested sizes fit comfortably in `int`.

## Test/build signals
Compile failures here affect all memblock suites. Runtime signals are assertion aborts plus optional verbose kselftest output emitted through `test_fail()` and `test_pass()`.
