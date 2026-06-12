# Research: sources/linux/kernel/kallsyms_selftest.c

## Purpose
`kallsyms_selftest.c` is a late boot selftest for kallsyms correctness, compression ratio, and lookup/iteration performance.

## Important APIs/Data Structures
- `struct test_item` pairs known symbol names with expected addresses.
- `struct test_stat` collects counts, timing, matched addresses, and bounds for lookup tests.
- Test fixtures include static/global variables and functions, a weak function, and known kernel allocation functions.
- `test_kallsyms_basic_function()` validates `kallsyms_lookup_name()`, `kallsyms_on_each_symbol()`, `kallsyms_on_each_match_symbol()`, and `lookup_symbol_name()`.
- `test_kallsyms_compression_ratio()` calculates compressed-name table size versus expanded symbol-name length.
- `test_perf_*()` functions log nanosecond timing for lookup and traversal APIs.

## Control Flow
`late_initcall(kallsyms_test_init)` starts a pinned kernel thread on CPU 0. The thread waits until `system_state == SYSTEM_RUNNING`, runs the basic correctness test, aborts on failure, then logs compression and performance measurements.

The correctness test first checks fixed test items, then walks all core kernel symbols whose addresses satisfy `is_ksym_addr()`. For each symbol it verifies reverse lookup, matching iteration, and that `kallsyms_lookup_name()` returns the first address reported by match iteration. Expensive full iteration is sampled randomly rather than performed for every symbol.

## Dependencies
- Production kallsyms APIs and private generated arrays via `kallsyms_internal.h`.
- Declarations from `kallsyms_selftest.h` for externally visible test symbols.
- Kernel thread creation, random bytes, vmalloc/vfree symbols, scheduler clock, and late initcall infrastructure.
- `CONFIG_KALLSYMS_ALL` expands the fixed data-symbol coverage.

## Integration Points
- Runs in the boot sequence after the system reaches the running state.
- Logs results through `pr_info()` with the `kallsyms_selftest:` prefix.
- Uses real kallsyms data from the built kernel, so it validates the generated symbol tables and runtime lookup code together.

## Risks
- Performance results are log-only and workload-dependent; they are not stable pass/fail thresholds.
- Random sampling means some `kallsyms_on_each_symbol()` equivalence checks vary across boots.
- The test assumes fixed symbols resolve uniquely; duplicate symbol names would be reported as failures for fixed test items.
- It allocates test state after boot and aborts on allocation failure.

## Test/Build Signals
- Successful run logs `start`, compression-ratio table, performance lines, and `finish`.
- Failure logs the symbol or API that failed and returns from the test thread without panicking.
- Build requires kallsyms support and the symbols declared in `kallsyms_selftest.h`.
