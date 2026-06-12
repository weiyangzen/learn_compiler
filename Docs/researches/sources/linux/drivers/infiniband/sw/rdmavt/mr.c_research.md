# Research: sources/linux/drivers/infiniband/sw/rdmavt/mr.c

## Purpose
This file implements rdmavt memory-region and key validation support. It manages the LKEY table, DMA/user/fast-register MRs, MR deregistration and reference cleanup, SG mapping, fast registration, invalidation, and LKEY/RKEY access checks for SGEs.

## Important APIs/Data Structures
Public and exported APIs include `rvt_driver_mr_init()`, `rvt_mr_exit()`, `rvt_get_dma_mr()`, `rvt_reg_user_mr()`, `rvt_dereg_mr()`, `rvt_alloc_mr()`, `rvt_map_mr_sg()`, `rvt_fast_reg_mr()`, `rvt_invalidate_rkey()`, `rvt_lkey_ok()`, and `rvt_rkey_ok()`. Key structures are `struct rvt_mr`, `struct rvt_mregion`, `struct rvt_lkey_table`, `struct rvt_sge`, and MR segment maps.

## Control Flow
Driver init allocates and initializes the RCU-protected LKEY table. MR allocation initializes segment maps and a percpu refcount, allocates an LKEY or special DMA MR pointer, and fills IB keys. User registration pins umem and stores page virtual addresses in segment maps. Deregistration removes keys, drops references, cleans QP references, waits for outstanding users, then frees maps and umem. SG mapping rebuilds segment entries from `ib_sg_to_pages()`. Fast register updates key/access/iova after validating PD and key generation. LKEY/RKEY checks look up MRs under RCU, validate publication, key, PD, bounds, and access, then initialize internal SGE state and take references.

## Dependencies
It depends on RDMA umem and SG helpers, RCU, vmalloc, percpu refs, rdmavt QP iteration/cleanup, tracepoints, and device parameters such as `lkey_table_size`.

## Integration Points
QP send/receive/RC paths call `rvt_lkey_ok()` and `rvt_rkey_ok()` to validate local and remote memory access. Driver registration calls MR init/exit, and RDMA core MR verbs call the lifecycle functions.

## Risks
Reference leaks can block deregistration until timeout. User MRs rely on `page_address()` and therefore expect addressable pages. LKEY generation/index bit layout depends on configured table size. DMA MR with key zero is restricted to kernel PDs.

## Test/Build Signals
Signals include MR init with valid lkey table size, DMA MR creation only for kernel PDs, user MR registration/deregistration, fast-reg/invalidate operations, and access-check failures for wrong PD, invalidated keys, out-of-bounds SGEs, or missing access flags.
