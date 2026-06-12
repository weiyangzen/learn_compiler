# Research: sources/linux/tools/testing/selftests/arm64/signal/testcases/sme_trap_non_streaming.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/testcases/sme_trap_non_streaming.c` defines the `SME SM trap unsupported instruction` signal testcase: Check that we get a SIGILL if we use an unsupported instruction in streaming mode.

## Important APIs and Data Structures

The exported data structure is `struct tdescr tde`, with descriptor fields `.descr`, `.feats_incompatible`, `.feats_required`, `.name`, `.run`, `.sig_ok`, `.trigger`.
Local helper/run symbols include:
- `sme_trap_non_streaming_trigger`
- `sme_trap_non_streaming_run`

## Control Flow

The signal harness selects this testcase through `tde`. Optional `.init` probes or prepares architectural state, `.trigger` can raise the expected synchronous exception, and `.run` validates or mutates the captured `ucontext_t`; success is reported when the expected signal and context checks match the descriptor.

## Dependencies

It depends on the common arm64 signal harness headers and local includes <signal.h>, <ucontext.h>, <sys/prctl.h>, "test_signals_utils.h", "testcases.h", plus kernel UAPI signal-context definitions for the records it inspects.

## Integration Points

The signal Makefile builds this file as one testcase object and links it with `test_signals.c`, `test_signals_utils.c`, `signals.S`, and `testcases.c`; runtime dispatch is entirely through the exported `tde` descriptor.

## Risks

The test is sensitive to kernel sigframe ABI details, feature availability, signal `si_code` values, vector-length state, and exact reserved-record sizes. A false failure can indicate either a kernel regression or a stale testcase assumption.

## Test and Build Signals

Test signals include the kselftest result for `SME SM trap unsupported instruction`, the expected signal fields in `tde`, timeout handling, and skip behavior when feature gates such as `FEAT_SME` are not satisfied.
