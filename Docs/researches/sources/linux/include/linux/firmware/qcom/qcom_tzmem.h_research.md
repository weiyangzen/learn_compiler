# Research: sources/linux/include/linux/firmware/qcom/qcom_tzmem.h

## Purpose
This header declares Qualcomm TrustZone memory pool management. It provides pool configuration, allocation/free helpers, physical-address translation, and optional shared-memory bridge creation for memory that secure firmware can consume.

## Important APIs/Data Structures
- `enum qcom_tzmem_policy` selects static, multiplier-based, or on-demand pool growth.
- `struct qcom_tzmem_pool_config` carries `initial_size`, growth `policy`, `increment`, and `max_size`.
- `struct qcom_tzmem_pool` is opaque to consumers.
- `qcom_tzmem_pool_new()`, `qcom_tzmem_pool_free()`, and `devm_qcom_tzmem_pool_new()` create and destroy pools.
- `qcom_tzmem_alloc()`, `qcom_tzmem_free()`, and `DEFINE_FREE(qcom_tzmem, ...)` manage individual allocations.
- `qcom_tzmem_to_phys()` maps a pool allocation to a physical address.
- `qcom_tzmem_shm_bridge_create()` and `_delete()` are active only when `CONFIG_QCOM_TZMEM_MODE_SHMBRIDGE` is enabled.

## Control Flow
A driver configures and creates a pool, allocates buffers with a `gfp_t`, converts them to physical addresses when invoking secure firmware, then frees the buffers or relies on cleanup helpers. In SHM bridge mode, the physical range can be explicitly bridged to secure firmware and later deleted.

## Dependencies
The file uses cleanup helpers, GFP flags, basic types, and forward declarations for `struct device` and the opaque pool.

## Integration Points
It supports SCM/QSEE/QTEE-style firmware calls that need memory with TrustZone-compatible ownership or mapping. The devm constructor integrates pool lifetime with device teardown.

## Risks
Pool growth policy must match firmware and driver memory pressure expectations. Static pools can exhaust; multiplier or on-demand pools must respect `max_size`. Callers must not pass non-tzmem pointers to `qcom_tzmem_to_phys()` or double-free allocations. SHM bridge stubs return success when disabled, so callers must understand the selected TZ memory mode.

## Test/Build Signals
Build signals include compiling users with and without `CONFIG_QCOM_TZMEM_MODE_SHMBRIDGE`. Runtime signals are allocation failures, physical address correctness in firmware calls, and successful bridge handle lifecycle when SHM bridge mode is enabled.
