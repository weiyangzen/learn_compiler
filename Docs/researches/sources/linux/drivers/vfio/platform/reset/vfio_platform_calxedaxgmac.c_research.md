# Research: sources/linux/drivers/vfio/platform/reset/vfio_platform_calxedaxgmac.c

## Purpose
This file provides deprecated reset support for Calxeda XGMAC devices assigned through VFIO platform. Its reset action disables DMA interrupts and stops MAC transmit/receive paths.

## Important APIs/data structures
The handler operates on `struct vfio_platform_device` region 0 and uses XGMAC register constants for MAC control, DMA control, and DMA interrupt enable. `xgmac_mac_disable()` clears DMA start/stop transmit and receive bits plus MAC TX/RX enable bits.

## Control flow
`vfio_platform_calxedaxgmac_reset()` logs a one-time deprecation warning, maps the first resource on demand, writes zero to the DMA interrupt enable register, and calls `xgmac_mac_disable()` to stop DMA and MAC traffic. Mapping failure returns `-ENOMEM`; otherwise reset returns success.

## Dependencies
The file depends on MMIO accessors, module support, and `vfio_platform_private.h` for platform device metadata and reset registration.

## Integration points
`module_vfio_reset_handler("calxeda,hb-xgmac", vfio_platform_calxedaxgmac_reset)` registers the reset function with the common VFIO platform reset list and provides the module alias used by `request_module("vfio-reset:%s", compat)`.

## Risks
The code performs a quiesce-style reset, not a full hardware reset, and assumes the first VFIO platform resource maps XGMAC registers. It is deprecated and may be removed. If the assigned device requires deeper reset state clearing, userspace may observe stale hardware state after reassignment.

## Test/build signals
Build requires `CONFIG_VFIO_PLATFORM_CALXEDAXGMAC_RESET`. Runtime signals include compatible-string autoload for `calxeda,hb-xgmac`, a one-time deprecation log, successful MMIO mapping, and no errors from VFIO open/close or `VFIO_DEVICE_RESET` when reset is required.
