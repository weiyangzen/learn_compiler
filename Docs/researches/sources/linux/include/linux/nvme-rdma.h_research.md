# Research: sources/linux/include/linux/nvme-rdma.h

## Purpose
`nvme-rdma.h` defines NVMe over RDMA connection-management constants and private-data structures. It specifies default port and queue sizes, CM record format, rejection status codes, status-to-string helper, and connect request/reply/reject payload layouts.

## Important APIs/Data Structures
- `NVME_RDMA_IP_PORT`, `NVME_RDMA_MAX_QUEUE_SIZE`, `NVME_RDMA_MAX_METADATA_QUEUE_SIZE`, and `NVME_RDMA_DEFAULT_QUEUE_SIZE` define transport defaults.
- `enum nvme_rdma_cm_fmt` currently defines `NVME_RDMA_CM_FMT_1_0`.
- `enum nvme_rdma_cm_status` enumerates connect-reject causes.
- `nvme_rdma_cm_msg()` maps rejection status to a diagnostic string.
- `struct nvme_rdma_cm_req`, `nvme_rdma_cm_rep`, and `nvme_rdma_cm_rej` define little-endian RDMA CM private data.

## Control Flow
The host sends `nvme_rdma_cm_req` private data during RDMA connection setup. The controller replies with `nvme_rdma_cm_rep` when accepting or `nvme_rdma_cm_rej` when rejecting. Error handling can translate the rejection status with `nvme_rdma_cm_msg()`.

## Dependencies
The header uses fixed-width kernel integer and endian types. It is consumed by NVMe RDMA host and target transport implementations that also depend on RDMA CM APIs.

## Integration Points
NVMe-oF RDMA connection establishment uses these payloads before normal NVMe fabrics connect command processing. Queue-size constants influence transport queue allocation and metadata support.

## Risks
RDMA CM private data sizes and endian fields must match the protocol exactly. Queue-size negotiation must reject unsupported host or controller sizes. Unknown rejection codes intentionally map to a generic string, so logs may be less specific for newer status values.

## Test/Build Signals
Tests should cover successful connect negotiation, each defined rejection status, boundary queue sizes, metadata queue sizing, and interop between host and target implementations using the default port 4420.
