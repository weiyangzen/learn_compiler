# Research: sources/linux/mm/kmsan/kmsan_test.c

## Purpose

`kmsan_test.c` is the KUnit suite for KernelMemorySanitizer. It intentionally creates initialized, uninitialized, copied, freed, vmapped, stack, heap, page, percpu, and Stack Depot scenarios, then verifies whether KMSAN emits or suppresses reports as expected.

## Important APIs/Data Structures

- `observed` stores the first captured KMSAN console report header for a test.
- `probe_console()` hooks the `console` tracepoint and captures lines containing `BUG: KMSAN:`.
- `struct expect_report` records the expected bug type and function symbol.
- `report_matches()`, `report_reset()`, and `report_available()` implement report matching.
- `USE(x)` forces a branch on a value to trigger compiler-inserted KMSAN checks.
- Test cases cover kmalloc/kzalloc, stack variables, parameter propagation, `kmsan_check_memory()`, vmap/vmalloc, UAF on slab/page/high-order pages, percpu propagation, printk, memcpy/memset, guarded vmalloc buffers, long origin chains, Stack Depot roundtrips, `kmsan_unpoison_memory()`, and `copy_from_kernel_nofault()`.

## Control Flow

At suite initialization, the test registers a console tracepoint probe and disables panic-on-KMSAN so expected reports do not halt the kernel. Each test resets the observed header, performs an operation that should either trigger or avoid KMSAN, and checks the captured header against the expected error type and symbol. Some tests reset the report mid-test to validate multiple expected reports.

Suite exit unregisters the tracepoint, synchronizes tracepoint removal, and restores the original `panic_on_kmsan` value. The test file is intentionally KMSAN-instrumented so normal compiler hooks participate in the scenarios.

## Dependencies

The suite depends on KUnit, console tracepoints, printk trace events, KMSAN public APIs, allocation APIs (`kmalloc`, `kzalloc`, `vmalloc`, `alloc_pages`, `vmap`), Stack Depot, copy-from-kernel nofault helpers, percpu accessors, and the runtime global `panic_on_kmsan`.

## Integration Points

This is the direct validation layer for `core.c`, `hooks.c`, `instrumentation.c`, `report.c`, and `shadow.c`. Its build is controlled by `CONFIG_KMSAN_KUNIT_TEST` in the KMSAN Makefile, which also enables sanitizer instrumentation for this file and suppresses intentional uninitialized warnings.

## Risks

Report matching relies on console text, symbol names, and tracepoint timing, so unrelated KMSAN reports or symbol-format changes can cause failures. The probe captures only the first relevant report until reset. Tests intentionally perform UAF and uninitialized reads, so they depend on `panic_on_kmsan` being disabled. Some expectations differ when `CONFIG_KMSAN_CHECK_PARAM_RETVAL` is enabled.

## Test/Build Signals

The KUnit suite name is `kmsan`. Passing tests indicate correct poisoning, unpoisoning, report classification, origin propagation, vmalloc metadata mapping, page metadata handling, and Stack Depot interaction. Build signals include `kmsan_test.o` being compiled only with `CONFIG_KMSAN_KUNIT_TEST` and with KMSAN instrumentation enabled.
