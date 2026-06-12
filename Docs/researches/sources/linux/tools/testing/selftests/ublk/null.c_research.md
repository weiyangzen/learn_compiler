# Research: sources/linux/tools/testing/selftests/ublk/null.c

## Purpose
This file implements the in-memory `null` ublk target, which completes I/O without backing storage and provides zero-copy/auto-buffer-registration coverage.

## Important APIs and Data Structures
Important functions are `ublk_null_tgt_init()`, `__setup_nop_io()`, `null_queue_zc_io()`, `null_queue_auto_zc_io()`, `ublk_null_io_done()`, `ublk_null_queue_io()`, and `ublk_null_buf_index()`. It uses injected-result io_uring NOP flags and ublk buffer registration helpers.

## Control Flow
Initialization creates a 250 GiB virtual block device with basic, DMA alignment, and segment parameters. Non-zero-copy I/O completes immediately with the requested byte count. Zero-copy paths register a buffer, submit an injected-result NOP, unregister the buffer, and complete once CQEs indicate all target work is done. Auto-zc fallback can return an invalid buffer index to force kernel fallback handling.

## Dependencies
It depends on liburing NOP injected-result support, ublk parameters, and helpers from `kublk.h`.

## Integration Points
The target is registered as `null` and is used heavily by generic tests for zero-copy limits, feature list, safe stop, load balancing, and batch/per-io behavior.

## Risks
Injected-result and fixed-buffer flags are kernel-feature dependent. Result accounting must ignore successful register/unregister CQEs correctly. Null target does not preserve data, so tests must not expect read-after-write persistence.

## Test/Build Signals
Successful init exposes expected sysfs queue limits. Runtime signals include fio success for workload-only tests and expected queue parameter values in `test_generic_03.sh`.
