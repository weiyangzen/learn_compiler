# Research: sources/linux/mm/memtest.c

## Purpose

`memtest.c` implements an early boot physical memory test controlled by the `memtest=` kernel parameter. It writes a sequence of fixed 64-bit patterns over free memblock ranges, verifies that the values can be read back, reserves bad physical ranges with memblock, and reports the total reserved bad memory through `/proc/meminfo` when procfs is enabled.

## Important APIs/Data Structures

- Static state includes `early_memtest_done`, `early_memtest_bad_size`, `memtest_pattern`, and the `patterns[]` table.
- Main functions are `early_memtest()`, `memtest_report_meminfo()`, `parse_memtest()`, `do_one_pass()`, `memtest()`, and `reserve_bad_mem()`.
- The code operates on `phys_addr_t` physical ranges, uses `__va()` to access early direct-mapped memory, and walks free memory with `for_each_free_mem_range()`.
- Bad memory is removed from future allocation by `memblock_reserve()`.

## Control Flow

Boot parameter parsing happens through `early_param("memtest", parse_memtest)`. With no argument, `parse_memtest()` enables one pass for each pattern; with an argument, it parses the requested number of passes into `memtest_pattern`; default zero leaves the feature disabled.

`early_memtest(start, end)` returns immediately when disabled. Otherwise it logs the number of tests and loops backward from `memtest_pattern - 1` to zero, selecting `patterns[i % ARRAY_SIZE(patterns)]` for each pass. The first pattern in the table is zero so the final pass can leave tested memory zeroed when the pass order reaches index zero.

`do_one_pass()` iterates over free memblock ranges, clamps each range to the requested start/end bounds, logs the tested span and pattern, then calls `memtest()`.

`memtest()` aligns the start address to 64-bit pattern width, writes the selected pattern across the range with `WRITE_ONCE()`, then reads it back with `READ_ONCE()`. Contiguous failures are coalesced into bad spans; each span is logged and reserved by `reserve_bad_mem()`, which also accumulates `early_memtest_bad_size`. A completed scan sets `early_memtest_done`.

`memtest_report_meminfo()` emits `EarlyMemtestBad` only when `CONFIG_PROC_FS` is enabled and a test completed. It reports the bad size in KiB, rounding nonzero sub-KiB totals up to 1 KiB.

## Dependencies

- Early boot memblock allocator/range tracking must be initialized enough for `for_each_free_mem_range()` and `memblock_reserve()`.
- Direct physical memory access depends on `__va()` being valid for the tested physical ranges at this early stage.
- Procfs reporting depends on `struct seq_file` and `CONFIG_PROC_FS`.
- Kernel command-line parsing depends on `early_param()`.

## Integration Points

- Architecture setup code calls `early_memtest(start, end)` for the platform's early-testable physical memory window.
- `/proc/meminfo` integration calls `memtest_report_meminfo()` to print `EarlyMemtestBad`.
- `memblock_reserve()` makes detected bad spans unavailable to subsequent boot-time and runtime allocators.
- User control is via the `memtest=` kernel command-line parameter.

## Risks

- The test writes directly to all free memblock memory in the selected range; it must run only before those ranges are used for live data.
- It can only detect simple write/read mismatches with the chosen patterns and does not replace ECC, firmware memory diagnostics, or later runtime memory failure handling.
- Alignment to 64-bit pattern width skips leading unaligned bytes, and reservation granularity follows contiguous failing 64-bit words.
- Very large memory systems can spend noticeable boot time because each pass writes and reads every free tested word.
- Bad-memory reservation after a pattern failure changes later `for_each_free_mem_range()` results, so subsequent passes naturally skip already reserved bad spans.

## Test/Build Signals

- Build signal: `memtest.o` is compiled when `CONFIG_MEMTEST` is enabled.
- Runtime signal: boot with `memtest=0` disables, `memtest=1` runs one pattern, and a bare `memtest` runs the full pattern table according to `parse_memtest()`.
- Expected observable output includes early boot `early_memtest: # of tests` logs, per-range pattern logs, bad memory reservation logs, and `EarlyMemtestBad` in `/proc/meminfo` after a completed successful or failing test.
- Useful validation includes command-line parsing, range clamping, contiguous bad-span coalescing, nonzero bad-size rounding in meminfo, and ensuring reserved bad ranges are excluded from later memblock allocations.
