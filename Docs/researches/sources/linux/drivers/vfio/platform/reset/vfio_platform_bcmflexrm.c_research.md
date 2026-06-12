# Research: sources/linux/drivers/vfio/platform/reset/vfio_platform_bcmflexrm.c

## Purpose
This file implements deprecated reset/shutdown support for Broadcom FlexRM ring manager devices assigned through VFIO platform. It walks ring register blocks and flushes active rings.

## Important APIs/data structures
The reset handler uses `struct vfio_platform_device` and its first region. Register layout constants include `RING_REGS_SIZE`, `RING_VER`, `RING_CONTROL`, and `RING_FLUSH_DONE`; `RING_VER_MAGIC` identifies valid ring blocks. `vfio_platform_bcmflexrm_shutdown()` performs the per-ring disable and flush sequence.

## Control flow
`vfio_platform_bcmflexrm_reset()` logs a one-time deprecation warning, maps region 0 on demand, then iterates over the region in `0x10000`-byte ring strides. For each block whose version register matches `RING_VER_MAGIC`, it disables the ring, sets the flush bit, waits up to one second for flush done, clears flush state, and waits up to one second for the done bit to clear. Per-ring errors are warned and ORed into the final return value.

## Dependencies
The file depends on MMIO helpers, millisecond delays, module support, and VFIO platform private reset interfaces. Kconfig restricts it to Broadcom iProc or compile-test builds.

## Integration points
`module_vfio_reset_handler("brcm,iproc-flexrm-mbox", vfio_platform_bcmflexrm_reset)` registers the compatible-string handler used by common VFIO platform reset lookup and module autoloading.

## Risks
The reset logic assumes ring registers are contiguous and aligned to `RING_REGS_SIZE`. The final error aggregation uses bitwise OR of errno values, which can obscure the first precise failure. A timeout can make open/close or explicit reset fail when reset is required. The handler is deprecated.

## Test/build signals
Build requires `CONFIG_VFIO_PLATFORM_BCMFLEXRM_RESET`. Runtime signals include handler autoload for `brcm,iproc-flexrm-mbox`, one deprecation log, per-ring shutdown with no timeout warnings, and expected nonzero return when a ring fails to flush.
