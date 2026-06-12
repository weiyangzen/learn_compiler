# Research: sources/linux/crypto/async_tx/raid6test.c

## Purpose
Provides a built-in RAID-6 async_tx self-test that generates data/parity pages, simulates dual-disk failures, invokes the async recovery helpers, and validates that reconstructed blocks match the originals.

## Important APIs/Data Structures
- Global page arrays: `data[]`, `dataptrs[]`, `recovi`, `recovj`, `spare`.
- `makedata()`: fills data pages with random bytes.
- `raid6_dual_recov()`: dispatches the appropriate recovery path for a pair of failures.
- `test_disks()` / `test()`: execute and verify combinations.
- Async helpers: `async_gen_syndrome()`, `async_xor()`, `async_raid6_datap_recov()`, `async_raid6_2data_recov()`, `async_syndrome_val()`.
- Completion callback `callback()` for asynchronous waits.

## Control Flow
Module init allocates `NDISKS + 3` pages, then runs a fixed suite of disk-count cases chosen to exercise special RAID and DMA edge cases: 4, 5, 11, 12, 24, and the full `NDISKS` configuration. For each case, `test()` fills random data, wipes parity pages, regenerates “known good” syndrome with `async_gen_syndrome()`, and iterates over every two-failure combination.

`raid6_dual_recov()` selects recovery logic by failure class:
- `P + Q`: regenerate syndrome only.
- `data + Q`: reconstruct data with XOR, then rebuild syndrome.
- `data + P`: call `async_raid6_datap_recov()`.
- `data + data`: call `async_raid6_2data_recov()`.

Each recovery is followed by `async_syndrome_val()` plus a completion wait. `test_disks()` then compares recovered pages against the saved originals with `memcmp()` and logs per-case status.

## Dependencies
- async_tx RAID helpers and syndrome validation.
- Page allocation and random byte generation.
- Late-init sequencing so DMA drivers are expected to be available first.

## Integration Points
- Registered with `late_initcall()`, so it participates as a boot/runtime self-test rather than a reusable API.
- Exercises both software and DMA-backed async_tx implementations indirectly.

## Risks
- Uses a hardcoded 3-second timeout; slow or wedged DMA paths show up as timeouts, but root-cause detail is limited.
- Global page arrays make the test module stateful and unsuitable for concurrent reuse.
- Always returns `0` from init after reporting failures, so failures are logged rather than causing module load failure.

## Test/Build Signals
- This file is itself the test signal for async RAID-6 behavior.
- Emits aggregate test/failure counts through `pr_info`.
- Module exit is empty; no persistent runtime service remains after init.
