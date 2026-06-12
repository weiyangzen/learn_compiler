# Research: sources/linux/include/linux/acct.h

## Purpose
This header defines kernel-side BSD process accounting hooks and conversion helpers for accounting time units.

## Important APIs/Data Structures
When `CONFIG_BSD_PROCESS_ACCT` is enabled, it declares `acct_collect()`, `acct_process()`, and `acct_exit_ns()`. It selects `acct_t` and `ACCT_VERSION` based on v3 and m68k configuration. Helpers `jiffies_to_AHZ()` and `nsec_to_AHZ()` convert kernel time to accounting ticks.

## Control Flow
Process exit paths collect accounting data, process accounting records, and clean namespace accounting state when enabled. Disabled builds compile accounting calls to no-ops. Conversion helpers use compile-time arithmetic branches to avoid precision loss where possible.

## Dependencies
It depends on UAPI accounting structs, pid namespaces, jiffies, `USER_HZ`, `TICK_NSEC`, `NSEC_PER_SEC`, and `do_div()`.

## Integration Points
Exit and namespace teardown code include this header to call accounting hooks without ifdefs at each callsite.

## Risks
Accounting format selection is ABI-visible. Time conversion overflow or precision mistakes can corrupt elapsed CPU/time fields.

## Test/Build Signals
Build with accounting enabled/disabled and v3/non-v3 formats. Runtime signals include correct accounting log records and namespace cleanup on process exit.
