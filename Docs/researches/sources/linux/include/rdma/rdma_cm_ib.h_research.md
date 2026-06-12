# Research: sources/linux/include/rdma/rdma_cm_ib.h

## Purpose
This header adds InfiniBand-specific RDMA CM support for setting an explicit SA path on an RDMA CM ID and defines the UDP QKey used by RDMA CM datagram service.

## Important APIs/Data Structures
The sole function declaration is `rdma_set_ib_path(struct rdma_cm_id *id, struct sa_path_rec *path_rec)`. It also defines `RDMA_UDP_QKEY` as `0x01234567`.

## Control Flow
Callers with a prepared `sa_path_rec` pass it to an RDMA CM ID before proceeding with IB-specific connection or datagram setup. The header itself only declares the operation.

## Dependencies
It depends on `rdma_cm.h` for `rdma_cm_id` and `rdma/ib_sa.h` for `sa_path_rec`.

## Integration Points
This is an IB SA-to-RDMA CM bridge for users that resolve or override path records outside the normal CM route resolution flow. `RDMA_UDP_QKEY` is shared by UD-style RDMA CM communication.

## Risks
Supplying a stale or mismatched path record can bind an ID to incorrect routing attributes. The explicit path must remain consistent with the ID address, device, port, P_Key, and service context.

## Test/Build Signals
Signals include IB CM/RDMA CM builds, tests that call `rdma_set_ib_path` with known SA path records, UD QKey interoperability, and connection setup using externally resolved paths.
