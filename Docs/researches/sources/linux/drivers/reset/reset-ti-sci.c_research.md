# Research: sources/linux/drivers/reset/reset-ti-sci.c

## Purpose
Exposes TI System Control Interface device reset bits through the Linux reset-controller framework.

## Important APIs/Data Structures
`struct ti_sci_reset_control` stores a TI SCI device ID, reset mask, and mutex. `struct ti_sci_reset_data` stores the reset controller, device, TI SCI handle, and an IDR mapping Linux reset IDs to controls.

## Control Flow
Probe obtains the TI SCI handle, initializes an IDR, configures two-cell OF translation, and registers the reset controller. `ti_sci_reset_of_xlate()` allocates a reset control from DT args `(dev_id, reset_mask)` and stores it in the IDR. Assert/deassert read the device reset state via TI SCI, update the mask under the per-control mutex, and write it back. Status reads the reset state and returns the masked bit value.

## Dependencies
Depends on TI SCI protocol APIs, OF reset specifiers, IDR, mutexes, platform devices, and reset-controller core.

## Integration Points
Compatible string is `ti,sci-reset`; consumers provide two reset cells. Reset state changes are firmware-mediated through `ti_sci_dev_ops`.

## Risks
The IDR allocates dynamic local IDs as consumers translate phandles, so duplicate DT specifiers create separate controls. Non-devm `reset_controller_register()` requires explicit unregister on remove.

## Test/Build Signals
Build requires `linux/soc/ti/ti_sci_protocol.h`. Runtime signals are successful TI SCI handle acquisition, OF translation, and firmware get/set reset calls returning zero.
