# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_dm.c

## Purpose

`uverbs_std_types_dm.c` implements device memory allocation and free methods for `UVERBS_OBJECT_DM`. It allows userspace to allocate provider-backed memory on an RDMA device and later use it for device-memory memory registrations.

## Important APIs and Data Structures

The main handler is `UVERBS_METHOD_DM_ALLOC`; destruction uses `UVERBS_METHOD_DM_FREE` and `uverbs_free_dm()`. Important structures include `ib_dm_alloc_attr`, `ib_dm`, `ib_uobject`, and the allocation attributes for length and alignment.

The object is declared with `UVERBS_TYPE_ALLOC_IDR()`, so userspace receives an IDR handle. `uverbs_def_obj_dm[]` gates the object on provider `dealloc_dm`, while the create handler additionally checks `alloc_dm`.

## Control Flow

Create retrieves the new uobject, checks for provider `alloc_dm`, copies length and alignment from userspace, and calls `ib_dev->ops.alloc_dm()`. On success it fills the returned `ib_dm` with device, length, uobject, and zeroed use count, then stores it in the uobject. Destruction checks `dm->usecnt`; if no memory registrations or other users remain, it calls provider `dealloc_dm()`.

## Dependencies

The file depends on `rdma_core.h`, `uverbs.h`, and `rdma/uverbs_std_types.h`. It uses provider ops `alloc_dm` and `dealloc_dm`, uverbs attribute copy helpers, and the uobject finalization path supplied by the ioctl dispatcher.

## Integration Points

Device memory objects are consumed by `uverbs_std_types_mr.c` through `UVERBS_METHOD_DM_MR_REG`. The DM object tree is registered by `uverbs_uapi.c` as part of the core API. Provider implementations own the actual allocation and release semantics.

## Risks

The use count must prevent freeing a DM object while MRs still reference it. Length and alignment are trusted after basic copy, so provider callbacks must validate hardware-specific constraints. Create and destroy support are gated separately, so unsupported providers must return clear errors rather than exposing partially usable APIs.

## Test and Build Signals

Tests should allocate and free DM objects, attempt free while a DM MR exists, pass unsupported providers, and validate unusual length/alignment values. Build signals include successful provider-op references and consistency of DM method and object ids.
