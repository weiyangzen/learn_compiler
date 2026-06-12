# Research: sources/linux/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el1t.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el1t.c` defines the `mangle_pstate_invalid_mode_el1t.c` signal testcase: an arm64 signal-frame edge case.

## Important APIs and Data Structures

The exported data structure is `struct tdescr tde`, with descriptor fields `tde` fields.
Local helper/run symbols include:
- `the testcase run function`

## Control Flow

The signal harness selects this testcase through `tde`. Optional `.init` probes or prepares architectural state, `.trigger` can raise the expected synchronous exception, and `.run` validates or mutates the captured `ucontext_t`; success is reported when the expected signal and context checks match the descriptor.

## Dependencies

It depends on the common arm64 signal harness headers and local includes "test_signals_utils.h", "testcases.h", "mangle_pstate_invalid_mode_template.h", plus kernel UAPI signal-context definitions for the records it inspects.

## Integration Points

The signal Makefile builds this file as one testcase object and links it with `test_signals.c`, `test_signals_utils.c`, `signals.S`, and `testcases.c`; runtime dispatch is entirely through the exported `tde` descriptor.

## Risks

The test is sensitive to kernel sigframe ABI details, feature availability, signal `si_code` values, vector-length state, and exact reserved-record sizes. A false failure can indicate either a kernel regression or a stale testcase assumption.

## Test and Build Signals

Test signals include the kselftest result for `mangle_pstate_invalid_mode_el1t.c`, the expected signal fields in `tde`, timeout handling, and skip behavior when feature gates such as `none` are not satisfied.
