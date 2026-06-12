# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_mr.c

## Purpose

`uverbs_std_types_mr.c` implements memory-region uverbs methods. It supports advising memory regions, registering device-memory MRs, querying MR keys and range information, registering dma-buf backed MRs, registering normal or dma-buf user MRs with optional DMAH hints, and destroying MRs.

## Important APIs and Data Structures

Handlers include `UVERBS_METHOD_ADVISE_MR`, `UVERBS_METHOD_DM_MR_REG`, `UVERBS_METHOD_QUERY_MR`, `UVERBS_METHOD_REG_DMABUF_MR`, and `UVERBS_METHOD_REG_MR`. Destruction uses `uverbs_free_mr()` and `UVERBS_METHOD_MR_DESTROY`.

Important structures include `ib_mr`, `ib_pd`, `ib_dm`, `ib_dmah`, `ib_sge`, `ib_dm_mr_attr`, and RDMA restrack entries. Key attributes include PD handle, DM handle, DMAH handle, address or FD source, IOVA, length, access flags, and response lkey/rkey fields.

## Control Flow

`ADVISE_MR` validates provider support, reads advice and flags, computes the SGE array length from the copied input buffer, and calls provider `advise_mr()`.

`DM_MR_REG` resolves DM and PD objects, reads offset, length, and access flags, requires `IB_ZERO_BASED`, validates MR access, checks the requested range against `dm->length`, calls provider `reg_dm_mr()`, initializes MR metadata, increments PD and DM use counts, adds restrack, finalizes the uobject, and returns lkey/rkey.

`REG_DMABUF_MR` reads offset, length, IOVA, FD, and access flags, checks page-offset alignment between offset and IOVA, validates access, calls provider `reg_user_mr_dmabuf()`, initializes the MR, increments PD use count, records restrack, and returns keys.

`REG_MR` supports two mutually exclusive input forms: address-based registration or FD plus FD offset. It validates required pairing, page-offset alignment, optional DMAH handle, allowed access flags, and provider support. It then calls either `reg_user_mr_dmabuf()` or `reg_user_mr()`, initializes the MR, increments PD and optional DMAH use counts, and returns keys.

`QUERY_MR` copies lkey, rkey, length, and optional IOVA. Destruction delegates to `ib_dereg_mr_user()`.

## Dependencies

The file depends on `rdma_core.h`, `uverbs.h`, `rdma/uverbs_std_types.h`, and `restrack.h`. It uses provider callbacks for MR registration, deregistration, and advice, plus access validation through `ib_check_mr_access()`.

## Integration Points

MRs depend on PD objects from `uverbs_std_types.c`, DM objects from `uverbs_std_types_dm.c`, and optional DMAH objects from `uverbs_std_types_dmah.c`. The object tree is chained into the core uAPI by `uverbs_uapi.c`; QPs and other work objects later consume MRs via lkey/rkey at the provider level.

## Risks

Access flag validation is security-sensitive because it controls remote access. Address, FD offset, and IOVA page alignment must be enforced. Use counts for PD, DM, and DMAH must be balanced by MR deregistration. The two registration forms in `REG_MR` must stay mutually exclusive to avoid ambiguous user ABI. Provider failure after partial MR initialization must not leave a visible uobject.

## Test and Build Signals

Tests should cover address registration, dma-buf registration, invalid mixed address/FD forms, misaligned IOVA and offset, unsupported access flags, DM range overflow, query output compatibility, advise SGE arrays, busy dependencies, and deregistration during file cleanup or provider removal.
