# Research: sources/linux/tools/testing/selftests/kvm/guest_print_test.c

## Purpose
This selftest validates guest-side `GUEST_PRINTF()` and formatted guest assertion output for supported integer, character, string, and pointer formats. It also checks that oversized formatted output aborts as expected.

## Important APIs/Data Structures
- `struct guest_vals` carries two values and an enum type into the guest.
- `TYPE_LIST` generates enum values, expected printf/assert format strings, and host helper functions for each supported format.
- `run_test()` consumes `UCALL_PRINTF`, `UCALL_ABORT`, and `UCALL_DONE` events.

## Control Flow
`main()` creates one VM/vCPU running `guest_code()`, then invokes generated helpers for matching and mismatching values across all supported types. Each helper formats expected host strings, syncs `vals` to the guest, and runs until guest completion. Guest code emits `GUEST_PRINTF` and then intentionally passes or fails `__GUEST_ASSERT` depending on the values. `test_limits()` runs a separate guest that prints a string larger than `UCALL_BUFFER_LEN` and expects `UCALL_ABORT`.

## Dependencies
The file depends on KVM VM/vCPU helpers, processor setup, `ucall_common.h`, and string formatting from libc. It open-codes `do_vcpu_run()` so intentional guest aborts can be inspected rather than treated as immediate host failures.

## Integration Points
The integration surface is the ucall printf/assert buffer protocol. Host code validates the exact string in `uc.buffer`, and `ucall_abort()` checks that the expected assertion message appears at the end of the full abort text.

## Risks
The test covers only explicitly listed format classes and excludes floating point. Values are passed through `u64` fields, so signed/width expectations depend on the generated C casts and format specifiers. Exact string matching is sensitive to libc formatting conventions for pointers and hex case.

## Test/Build Signals
Success is all generated format cases producing expected `UCALL_PRINTF`/`UCALL_ABORT`/`UCALL_DONE` sequences. The limit test must abort on oversized output.
