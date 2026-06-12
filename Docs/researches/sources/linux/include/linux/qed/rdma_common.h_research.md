# Research: sources/linux/include/linux/qed/rdma_common.h

## Purpose
This header centralizes common RDMA firmware-facing constants and small wire-layout structures for the QED hardware stack. It is a shared vocabulary between driver code and firmware command/data formats.

## Important APIs/data structures
Constants define reserved keys, ring page size, maximum SGEs per SQ/RQ WQE, maximum RDMA resources, statistic-counter counts, and the RDMA task protocol ID. `struct rdma_srq_id` identifies a shared receive queue by SRQ index and opaque function ID. `struct rdma_srq_producers` stores little-endian producer counters for SRQ SGE and WQE streams.

## Control flow
There is no executable control flow in this header. Runtime code consumes the constants to size resources and fills the little-endian structures before passing them to firmware or shared-memory regions.

## Dependencies
The file relies on types and constants supplied by the broader QED firmware interface, including `MAX_NUM_VPORTS`, `MAX_NUM_VPORTS_K2`, `MAX_NUM_VPORTS_BB`, and `PROTOCOLID_ROCE`. It uses Linux fixed-endian integer types such as `__le16` and `__le32`.

## Integration points
QED RDMA setup, queue creation, SRQ handling, and statistics paths use these definitions to maintain ABI compatibility with firmware. RoCE-specific headers build on the same RDMA task identity.

## Risks
The constants are effectively firmware ABI. Changing limits or field widths can break hardware command encoding, resource accounting, or endian expectations. Missing includes for the QED base constants will surface as compile failures in consumers.

## Test/build signals
Primary signals are successful QED/QEDR builds and firmware command validation. RDMA stress tests that create many CQs, PDs, TIDs, and SRQs help reveal mismatches between driver-side limits and firmware expectations.
