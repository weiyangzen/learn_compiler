# Research: sources/linux/drivers/crypto/caam/qi.h

## Purpose
This header defines the public request/context API for the CAAM Queue Interface backend used on DPAA1 systems.

## Important APIs/Data Structures
- `struct caam_drv_ctx`: opaque-ish per-session backend context containing preheader, shared descriptor, request/response FQs, refcount, CPU affinity, and device pointer.
- `struct caam_drv_req`: per-request compound scatter/gather table plus callback and caller context.
- `typedef caam_qi_cbk`: completion callback signature.
- `enum optype`: operation direction marker.
- Public functions: `caam_drv_ctx_init()`, `caam_qi_enqueue()`, `caam_drv_ctx_busy()`, `caam_drv_ctx_update()`, `caam_drv_ctx_rel()`, `caam_qi_init()`, `qi_cache_alloc()`, `qi_cache_free()`.
- Global congestion indicator: `extern bool caam_congested`.

## Control Flow
No standalone runtime logic exists in the header. It defines the objects filled and consumed by `qi.c` and higher-level QI-backed algorithm code.

## Dependencies
- QMan types from `soc/fsl/qman.h`.
- CAAM descriptor constants/helpers from `desc.h` and `desc_constr.h`.
- Generic crypto and kernel types from `compat.h`.

## Integration Points
- Main contract between `qi.c` and CAAM algorithm implementations that target the QI backend.
- Shared descriptors built elsewhere are passed into `caam_drv_ctx_init()` through this interface.

## Risks
- Some fields that appear public are backend-private by convention only; misuse by callers can corrupt queue state.
- `caam_drv_ctx_busy()` is declared here but implemented outside this subset, so users need the broader CAAM QI stack linked correctly.

## Test/Build Signals
- Compile-time interface only.
- Runtime behavior is realized through `qi.c` and its higher-level algorithm users.
