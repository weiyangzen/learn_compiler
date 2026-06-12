# Research: sources/linux/tools/testing/selftests/ublk/stripe.c

## Purpose
This file implements a striped file-backed ublk target that distributes read/write I/O across multiple equal-sized backing files.

## Important APIs and Data Structures
It defines `struct stripe_conf`, `struct stripe`, and `struct stripe_array`. Key helpers allocate/free stripe arrays, calculate per-file iovec segments, translate ublk ops to readv/writev operations, queue read/write/flush target I/O, process completions, initialize/deinitialize the target, parse `--chunk_size`, and print usage.

## Control Flow
Initialization validates chunk size power-of-two and bounds, opens backing files, trims each size to chunk alignment, requires equal sizes, stores stripe config, and sets device size to the sum. Each read/write request is split into per-file iovecs based on sector range and chunk layout, then queued as readv/writev SQEs, optionally with buffer registration for zero-copy. Completion checks for errors or short I/O and completes the original ublk request.

## Dependencies
It depends on backing-file helpers, liburing vectored I/O, ublk descriptors, and target registration in `kublk.c`.

## Integration Points
It is exposed as target `stripe` and used by auto-zc and batch tests that create multiple backfiles.

## Risks
All backing files must be the same aligned size. Integrity is explicitly unsupported, and auto-zc fallback is rejected. The split/merge accounting is sensitive to chunk size, sector alignment, and CQE ordering.

## Test/Build Signals
Successful init prints stripe shift and file count. Runtime pass signals include successful mkfs/mount over the striped `/dev/ublkbN`; short I/O logs errors and fails the request.
