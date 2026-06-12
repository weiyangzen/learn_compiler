# Research: sources/linux/tools/testing/selftests/arm64/mte/check_buffer_fill.c

## Purpose
Validates MTE behavior for byte writes, underflow/overflow writes, block copies, and initial allocation tags across mmap and mprotect-backed memory.

## Important APIs/Data Structures
`sizes[]` covers small, granule-adjacent, and page-adjacent sizes. `enum mte_block_test_alloc` enumerates untagged/tagged source-destination combinations. Key helpers are `check_buffer_by_byte()`, `check_buffer_underflow_by_byte()`, `check_buffer_overflow_by_byte()`, `check_buffer_by_block_iterate()`, `check_buffer_by_block()`, `compare_memory_tags()`, and `check_memory_initial_tags()`. It relies heavily on `cur_mte_cxt` and allocation/tag helpers from `mte_common_util.h`.

## Control Flow
`main()` fills page-size-dependent entries, runs `mte_default_setup()`, installs a SIGSEGV handler, sets a 20-test plan, then evaluates byte-fill, underflow, overflow, block-copy, and initial-tag cases. Each case switches MTE mode, allocates tagged ranges, performs writes or copies, waits for possible faults, and compares observed fault state and memory contents with sync/async/no-error expectations.

## Dependencies
Depends on `kselftest.h`, `mte_common_util.h`, `mte_def.h`, signal handling from common utilities, MTE-enabled hardware/kernel, and helper allocation routines.

## Integration Points
One of the main functional MTE memory access tests built by the MTE Makefile and linked with `mte_common_util.c`/`mte_helper.S`.

## Risks
Async fault timing is inherently imprecise, so checks rely on `mte_wait_after_trig()`. Underflow and overflow tests intentionally access outside the logical buffer; allocation helper correctness is essential to avoid unrelated faults. Page-size substitutions happen at runtime.

## Test/Build Signals
Uses `ksft_set_plan(20)`, `evaluate_test()`, `ksft_print_cnts()`, and returns pass only when kselftest failure count is zero.
