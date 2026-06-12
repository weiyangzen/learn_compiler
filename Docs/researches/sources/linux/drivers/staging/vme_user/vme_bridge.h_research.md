# Research: sources/linux/drivers/staging/vme_user/vme_bridge.h

## Purpose
`vme_bridge.h` is the internal bridge-provider contract for the VME framework. It defines the concrete resource containers owned by a bridge, the bridge callback table, interrupt callback storage, error handler structure, and bridge registration/error/IRQ entry points used by hardware-specific bridge drivers.

## Important APIs/data structures
`struct vme_bridge` is central: it names and numbers the bridge, owns lists of master, slave, DMA, LM resources, VME devices, and error handlers, stores the parent device and driver-private pointer, and supplies callbacks for all hardware operations. Resource structures include `vme_master_resource` with a spinlock, PCI bus resource, and mapped kernel base; `vme_slave_resource`, `vme_dma_resource`, and `vme_lm_resource` with mutexes and capability metadata. DMA attribute payloads are split into pattern, PCI, and VME forms. `struct vme_irq` stores per-level callback arrays for `VME_NUM_STATUSID` vectors.

## Control flow
Bridge drivers allocate and initialize a `struct vme_bridge`, populate resource lists, set callback function pointers, and call `vme_register_bridge()`. Generic APIs in `vme.c` later acquire resources from those lists and dispatch into the callback table. Hardware interrupt handlers call `vme_irq_handler()` or `vme_bus_error_handler()` to re-enter the framework.

## Dependencies
This header includes `vme.h` and relies on kernel list, mutex, spinlock, resource, DMA, and device types being available to includers. It is not intended as a userspace ABI.

## Integration points
`vme_fake.c` and `vme_tsi148.c` both implement the callback contract defined here. `vme.c` consumes every list and callback field. `vme_user.c` is insulated from this header and talks through `vme.h`.

## Risks
The callback table allows partially implemented bridges; generic wrappers return `-EINVAL` for missing callbacks, but a bridge with inconsistent capabilities can fail at runtime. Resource list entries are stored in client-facing `struct vme_resource` wrappers, so bridge teardown must unregister devices before freeing resource containers. `struct vme_irq.callback` indexes assume valid levels and vector IDs.

## Test/build signals
Build errors in bridge drivers usually indicate callback or resource-structure contract drift. Runtime validation includes successful bridge registration, resource request compatibility checks, and bridge IRQ handlers invoking framework callbacks without spurious interrupt warnings.
