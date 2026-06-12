# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/rmgr/interface/ia_css_rmgr.h

## Purpose
This header declares the top-level CSS resource manager lifecycle and the common pattern used by typed resource pools.

## Important APIs/data structures
The public lifecycle APIs are `ia_css_rmgr_init()` and `ia_css_rmgr_uninit()`. Storage-class macros switch typed resource functions between extern and static inline. The header documents the expected naming contract for `init`, `uninit`, `acq`, `rel`, and refcount operations, then includes `ia_css_rmgr_vbuf.h`.

## Control flow
Callers initialize the resource manager before using typed pools and uninitialize it during shutdown. Typed pool functions are selected through included headers and storage macros.

## Dependencies
It depends on CSS error definitions and the vbuf resource manager header.

## Integration points
`rmgr.c` implements the top-level lifecycle by initializing/uninitializing vbuf pools. Other resource types can follow the documented contract.

## Risks
Header recursion with `ia_css_rmgr_vbuf.h` depends on include guards. The storage-class macro mode must match whether inline implementations are available in the build.

## Test/build signals
Build should validate both normal extern mode and any inline mode used by the tree. Runtime tests should verify init failure unwinds initialized pools.
