# Research: sources/linux/lib/raid6/test/test.c

## Purpose
This userspace program tests RAID6 syndrome generation, XOR-syndrome updates, algorithm selection, and recovery implementations. It creates deterministic-sized in-memory disk pages and verifies recovery across pairs of simulated failed disks.

## Important APIs/Data Structures
The test uses `NDISKS = 16`, page-aligned `data[NDISKS][PAGE_SIZE]`, `dataptrs`, and two recovery scratch pages `recovi` and `recovj`. It consumes `raid6_recov_algos`, `raid6_algos`, global `raid6_call`, `raid6_2data_recov`, `raid6_datap_recov`, `raid6_dual_recov()`, and `raid6_select_algo()` from the RAID6 framework.

## Control Flow
`makedata()` fills selected disks with random bytes and updates `dataptrs`. `test_disks()` substitutes two disk pointers with scratch buffers, calls `raid6_dual_recov()`, compares reconstructed bytes against originals, skips the unimplemented data-plus-Q scenario, prints a per-case status, and restores pointers. `main()` iterates every valid recovery backend, then every valid generation backend, generates fresh P/Q, tests all two-disk failures, and, for backends with `xor_syndrome`, simulates read-modify-write updates before retesting.

## Dependencies
The program depends on the userspace RAID6 archive built by the sibling Makefile, C library functions, `<linux/raid/pq.h>`, and `PAGE_SIZE`-aligned buffers.

## Integration Points
It is the primary validation harness for the RAID6 files in this work item. It exercises architecture-specific implementations indirectly through `raid6_algos` and `raid6_recov_algos`, making it useful for catching mismatches between generation and recovery backends.

## Risks
The random data is generated with `rand()` without explicit seeding, which is acceptable for repeatability but not exhaustive. The test intentionally treats data-plus-Q failures as success because that path is equivalent to RAID5 plus Q recomputation and is not implemented. It tests one fixed disk count and page-sized buffers, so unusual stripe sizes are not covered.

## Test/Build Signals
A clean run prints `OK` for supported failure pairs and returns zero. Nonzero exit or `*** ERRORS FOUND ***` indicates a syndrome or recovery mismatch. The final `raid6_select_algo()` call also provides a selection smoke test.

