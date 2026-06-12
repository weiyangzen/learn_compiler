# Research: sources/linux/drivers/vfio/platform/reset/vfio_platform_amdxgbe.c

## Purpose
This file provides a deprecated VFIO platform reset handler for AMD XGBE devices compatible with `amd,xgbe-seattle-v1a`. It resets the PHY and MAC enough for safe reassignment through VFIO platform.

## Important APIs/data structures
The handler receives `struct vfio_platform_device *` and uses `vdev->regions[0]` as XGMAC registers and `vdev->regions[1]` as XPCS registers. Helper functions `xmdio_read()` and `xmdio_write()` access MDIO MMD registers through MMIO. Register constants cover DMA mode/status, MAC interrupt/status, MDIO AN interrupt registers, and PCS MMD selection.

## Control flow
`vfio_platform_amdxgbe_reset()` emits a deprecation warning once, ioremaps the XGMAC and XPCS regions on demand, asserts PHY reset through `MDIO_CTRL1_RESET`, polls for reset completion, disables auto-negotiation and AN interrupts, clears AN interrupt state, triggers MAC software reset through `DMA_MR`, and polls until the MAC reset bit clears. Timeout conditions warn but the function returns success unless mapping fails.

## Dependencies
The file depends on Linux MMIO helpers, MDIO UAPI definitions, sleep/delay helpers, and `vfio_platform_private.h` for `struct vfio_platform_device` and the reset registration macro.

## Integration points
`module_vfio_reset_handler("amd,xgbe-seattle-v1a", vfio_platform_amdxgbe_reset)` registers the handler into the VFIO platform reset registry and exports a `vfio-reset:` module alias for autoloading from `vfio_platform_get_reset()`.

## Risks
The code assumes region order and register layout match the native AMD XGBE driver expectation. Reset timeouts only produce warnings, so VFIO may continue with hardware not fully reset. The handler is deprecated, and the ioremap results are cached in platform region state until common cleanup unmaps them.

## Test/build signals
Build requires `CONFIG_VFIO_PLATFORM_AMDXGBE_RESET`. Runtime signals include one deprecation log, successful autoload through the compatible string, absence of `XGBE PHY reset timeout` or `MAC SW reset failed` warnings, and a clean `VFIO_DEVICE_RESET` or open/close reset path.
