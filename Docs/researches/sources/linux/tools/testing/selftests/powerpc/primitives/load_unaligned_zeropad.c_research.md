# Research: sources/linux/tools/testing/selftests/powerpc/primitives/load_unaligned_zeropad.c

## Purpose
Builds a userspace harness for load_unaligned_zeropad by protecting a second page, catching SIGSEGV, applying exception-table fixups, and comparing zero-padded loads.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct extbl_entry`, `struct sigaction`.
- Important functions/entry points: `__fls()`, `protect_region()`, `unprotect_region()`, `segv_handler()`, `setup_segv_handler()`, `do_one_test()`, `test_body()`, `main()`.
- Important macros/constants: `FIXUP_SECTION`.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. The test maps two pages, protects the second page, attempts cross-page unaligned loads, lets the SIGSEGV handler consult exception-table entries, and compares the fixed-up result with an unprotected reference load. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<stdlib.h>`, `<string.h>`, `<stdio.h>`, `<stdbool.h>`, `<signal.h>`, `<unistd.h>`, `<sys/mman.h>`, `"word-at-a-time.h"`, `"utils.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `word-at-a-time.h`, `utils.h`.
- Depends on mmap/mprotect behavior for sample buffers, shared synchronization memory, or protected-page fault tests.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.
- The file belongs to the primitives selftest area and supports or builds low-level memory/string primitive tests isolated from the full kernel tree.

## Risks
- mmap buffer parsing and protected-page tests depend on page size, memory ordering, and correct signal/fault metadata.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
