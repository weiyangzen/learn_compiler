# Research: sources/linux/drivers/crypto/caam/debugfs.c

## Purpose
This file builds the CAAM debugfs surface for controller-level counters, fault registers, optional key blobs, and QI congestion accounting. It is purely an observability helper for developers and system integrators.

## Important APIs/Data Structures
- `caam_debugfs_u32_get()` / `caam_debugfs_u64_get()`: endian-aware debugfs readers for CAAM register-backed values.
- `caam_debugfs_init()`: creates the `ctl` directory and populates controller metrics.
- `caam_debugfs_qi_congested()` / `caam_debugfs_qi_init()`: optional QI congestion counter support.
- Uses `struct debugfs_blob_wrapper` fields stored in `struct caam_drv_private`.

## Control Flow
Controller probe calls `caam_debugfs_init()` with the controller private state, a performance monitor register block, and a root dentry. The function creates a `ctl` directory, adds counter files for requests/bytes/fault state, and, when page-0 access is allowed outside OP-TEE, exposes internal KEK/TKEK/TDSK material as debugfs blobs. If QI support is built, `caam_debugfs_qi_init()` adds a separate `qi_congested` counter and `caam_debugfs_qi_congested()` increments it from the congestion callback path.

## Dependencies
- Kernel debugfs APIs and CAAM register/driver-private layout from `regs.h` and `intern.h`.
- Endianness helpers such as `caam32_to_cpu()` and `caam64_to_cpu()`.

## Integration Points
- Called from `ctrl.c` during probe.
- QI backend calls the congestion helper from `qi.c`.
- Uses controller-private debugfs blob storage fields declared in `intern.h`.

## Risks
- Exposing internal covering keys is intentionally gated only by `optee_en`; misuse in insecure environments could leak sensitive material.
- Debugfs is non-production-facing by convention, so ABI stability is intentionally weak.

## Test/Build Signals
- Compiled conditionally through `CONFIG_DEBUG_FS` and optionally `CONFIG_CRYPTO_DEV_FSL_CAAM_CRYPTO_API_QI`.
- No formal tests; successful creation/removal of debugfs nodes is the primary runtime signal.
