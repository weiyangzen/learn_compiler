# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/intr.c

## Purpose
Implements NVKM interrupt registration, masking, top-level IRQ handling, subdevice handler routing, and interrupt arming.

## Important APIs/data structures
Exports interrupt add/install/dtor/ctor, arm/unarm/rearm, handler add, allow/block, and translation helpers. Uses `struct nvkm_intr`, `struct nvkm_inth`, `struct nvkm_intr_data`, device interrupt lists by priority, per-leaf masks/stat arrays, and top-level device lock.

## Control flow
Interrupt sources register leaves and masks. Handlers translate requested interrupt type to leaf/mask and join a priority list. IRQ handling unarms, gathers pending source masks, checks bus liveness, invokes allowed handlers by priority, blocks unhandled storming bits, then rearms. Rearm also lazily adds legacy subdevice handlers.

## Dependencies
Depends on device IRQ callback, subdevice/top discovery, PCI/bus access, spinlocks, Linux IRQ APIs, and per-source `pending/reset/block/allow/rearm/unarm` callbacks.

## Integration points
Central interrupt path for NVKM engines/subdevices and display vblank priority handling.

## Risks
Mask/allow state is shared under spinlock; incorrect locking can lose interrupts. Unhandled interrupts are blocked to protect from storms, which can hide functional events. Bus-off detection reads register zero and aborts handling.

## Test/build signals
Runtime tests include IRQ install/remove, handler priority ordering, allow/block, legacy subdevice routing, storm handling, and suspend/resume arm/unarm.
