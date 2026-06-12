# Research: sources/linux/include/rdma/rw.h

## Purpose
`rw.h` declares the RDMA read/write context helper API used by upper-layer protocols to map local memory, prepare RDMA READ/WRITE work requests, optionally handle registration/signature flows, and post or chain those work requests on a QP.

## Important APIs/Data Structures
`struct rdma_rw_ctx` tracks the number of RDMA operations, a type tag, and one of several mapping modes: a single SGE, multiple mapped SGEs, an IOVA-based bvec mapping, or a registration context containing SG table, MR, REG WR, invalidate WR, SGE, and RDMA WR.

Main APIs are `rdma_rw_ctx_init()`, `rdma_rw_ctx_destroy()`, `rdma_rw_ctx_init_bvec()`, `rdma_rw_ctx_destroy_bvec()`, `rdma_rw_ctx_signature_init()`, `rdma_rw_ctx_destroy_signature()`, `rdma_rw_ctx_wrs()`, and `rdma_rw_ctx_post()`. QP/MR sizing helpers include `rdma_rw_mr_factor()`, `rdma_rw_max_send_wr()`, `rdma_rw_init_qp()`, `rdma_rw_init_mrs()`, and `rdma_rw_cleanup_mrs()`.

## Control Flow
Callers initialize a context from a scatterlist, bvec iterator, or signature scatterlists. The helper maps DMA and selects a representation based on device/QP capabilities and memory shape. Callers then either retrieve a WR chain with `rdma_rw_ctx_wrs()` or post it directly with `rdma_rw_ctx_post()`. Destroy helpers unmap DMA and release temporary MRs after completion or error.

## Dependencies
This header depends on Linux bvec, DMA mapping, scatterlist, RDMA verbs, RDMA CM, and MR pool interfaces. Signature paths depend on `struct ib_sig_attrs`, which is defined in `signature.h` through RDMA verbs inclusion paths.

## Integration Points
The API is used by kernel RDMA consumers that need data movement without hand-building every MR registration and RDMA WR. It integrates with QP initialization so callers reserve enough send WRs and MRs before I/O begins, and with `ib_cqe` completion callbacks via the work-request chain functions.

## Risks
The primary risks are DMA mapping lifetime, direction mismatches, insufficient QP send WR/MR provisioning, and failing to call the matching destroy function for the initialization mode. Signature paths add protection SG handling and can fail if metadata layout does not match device capabilities.

## Test/Build Signals
Build signals include consumers compiling against all three initialization variants and device capability paths. Runtime signals include successful DMA map/unmap balance, correct WR chain ordering, no send queue exhaustion under max contexts, proper error unwinding, and data integrity for READ, WRITE, bvec, and signature-protected transfers.
