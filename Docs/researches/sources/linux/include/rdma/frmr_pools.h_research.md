# Research: sources/linux/include/rdma/frmr_pools.h

## Purpose
`frmr_pools.h` declares a small RDMA API for fast-register memory-region pool management. It lets an `ib_device` initialize provider-backed pools and push or pop `ib_mr` objects using vendor-derived FRMR keys.

## Important APIs/Data Structures
- `struct ib_frmr_key` describes a pool key with vendor key, optional kernel-only vendor key, number of DMA blocks, access flags, and ATS flag.
- `struct ib_frmr_pool_ops` provides provider callbacks to create FRMR handles, destroy them, and build normalized keys.
- Public functions are `ib_frmr_pools_init()`, `ib_frmr_pools_cleanup()`, `ib_frmr_pool_pop()`, and `ib_frmr_pool_push()`.

## Control Flow
A provider initializes pools for an `ib_device` with callback operations. When an MR needs a fast-register backing object, code pops from the pool; when done, it pushes the MR back. Cleanup destroys outstanding pool resources through the supplied callbacks.

## Dependencies
The header depends on Linux integer types and page definitions, with forward declarations for `struct ib_device` and `struct ib_mr`.

## Integration Points
This API integrates with RDMA core memory registration and provider-specific FRMR allocation. The vendor key fields allow hardware-specific key construction while keeping the pool interface generic.

## Risks
Kernel-only pool selection hinges on `kernel_vendor_key`; exposing such keys through user paths would be a security bug. Pool push/pop must match MR lifetime and access flags. Provider callbacks must handle partial creation and destruction counts correctly.

## Test/Build Signals
Compile signals come from providers implementing `ib_frmr_pool_ops`. Runtime signals include successful pool initialization, no MR leaks after cleanup, stable pop/push under load, and correct behavior for ATS and access-flag combinations.
