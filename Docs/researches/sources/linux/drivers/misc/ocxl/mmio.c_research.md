# Research: sources/linux/drivers/misc/ocxl/mmio.c

## Purpose
Exports helper functions for kernel clients to read, write, set, and clear 32-bit and 64-bit values in an AFU global MMIO area with selectable endianness.

## Important APIs/Data Structures
Exports `ocxl_global_mmio_read32/64()`, `ocxl_global_mmio_write32/64()`, `ocxl_global_mmio_set32/64()`, and `ocxl_global_mmio_clear32/64()`. The functions operate on `struct ocxl_afu`, especially `afu->global_mmio_ptr` and `afu->config.global_mmio_size`, and accept `enum ocxl_endian`.

## Control Flow
Each function validates that the requested offset plus access width is within the configured MMIO size. On big-endian hosts, `OCXL_HOST_ENDIAN` is normalized to `OCXL_BIG_ENDIAN`. Reads use `readl/readq` or big-endian variants; writes and read-modify-write helpers use corresponding I/O accessors.

## Dependencies
Depends on OCXL internal AFU state, Linux MMIO accessors, exported symbol infrastructure, and endian definitions from public OCXL headers.

## Integration Points
These helpers form the in-kernel MMIO API for AFU-specific drivers. They complement the sysfs binary `global_mmio_area` path in `sysfs.c`, which exposes the same global MMIO region to userspace.

## Risks
Read-modify-write helpers are not locked here; callers must serialize concurrent register updates if hardware requires atomicity. `ocxl_global_mmio_clear64()` performs an endian-specific write and then unconditionally performs a native `writeq()`, which can duplicate or override the intended endian behavior.

## Test/Build Signals
Build should export all symbols with OCXL enabled. Runtime tests should cover bounds rejection, host-endian behavior on big-endian builds, and read-modify-write correctness against emulated or real AFU registers.
