# Research: sources/linux/tools/testing/selftests/ublk/kublk.h

## Purpose
This header is the shared internal contract for the `kublk` ublk test server and its targets.

## Important APIs and Data Structures
It defines constants for device paths, queue limits, buffer sizes, `struct dev_ctx`, `struct ublk_ctrl_cmd_data`, `struct ublk_io`, `struct ublk_tgt_ops`, `struct ublk_tgt`, `struct ublk_queue`, batch buffer structs, `struct ublk_thread`, `struct ublk_dev`, inline helpers for integrity, user_data encoding/decoding, buffer registration, result marking, queue feature checks, batch buffer indices, and external target ops.

## Control Flow
The header has no standalone runtime flow. It is included by `kublk.c`, batch support, and target implementations, providing the inline operations used when preparing commands, decoding CQEs, choosing data paths, and completing ublk I/O.

## Dependencies
It depends on POSIX headers, pthreads, liburing, Linux io_uring and ublk command headers, local `ublk_dep.h`, and `utils.h`.

## Integration Points
It is the integration point between the main server, batch code, backing-file code, null/stripe/fault targets, and shell-triggered command-line options.

## Risks
The inline user_data bit packing assumes field widths and queue limits; mismatches can corrupt CQE decoding. The header exposes many mutable structures, so target code must preserve shared invariants for refcounts, flags, and buffer indexes.

## Test/Build Signals
Build failures here affect all ublk C files. Runtime validation is indirect through successful kublk commands, target I/O, batch tests, and integrity/zero-copy feature tests.
