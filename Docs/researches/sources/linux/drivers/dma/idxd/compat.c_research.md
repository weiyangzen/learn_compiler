# Research: sources/linux/drivers/dma/idxd/compat.c

## Purpose
This file provides a compatibility driver named `dsa` that restores bind/unbind sysfs behavior for the IDXD bus. It does not drive hardware directly; instead it redirects bind requests to the appropriate modern subdriver.

## Important APIs/data structures
- Sysfs store handlers: `unbind_store`, `bind_store`.
- Compatibility attributes grouped in `dsa_drv_compat_groups`.
- Stub probe/remove: `idxd_dsa_drv_probe`, `idxd_dsa_drv_remove`.
- Exported module driver object: `struct idxd_device_driver dsa_drv`.
- Uses `module_idxd_driver(dsa_drv)` from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Control flow
- `unbind_store()` finds the named device on the driver’s bus and detaches it if currently bound.
- `bind_store()` finds the named device, refuses rebinding unless the current driver is exactly the compatibility driver, then selects the real target driver:
  - device types `IDXD_DEV_DSA`/`IDXD_DEV_IAX` are rebound to `idxd`
  - WQ devices are rebound to `dmaengine` for kernel WQs or `user` for user WQs
- It then calls `device_driver_attach()` on that real driver.
- `dsa_drv` itself advertises no supported device types (`IDXD_DEV_NONE`) and its probe returns `-ENODEV`, so its value is the sysfs compatibility surface rather than active binding.

## Dependencies
- Linux device/bus core and the internal IDXD bus types from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).
- Registered drivers `idxd`, `dmaengine`, and `user`.

## Integration points
- Installed as an optional compatibility module/object through [Makefile](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/Makefile).
- Bridges older userspace expectations of `/sys/bus/dsa/drivers/dsa/{bind,unbind}` to the newer split-driver model.

## Risks
- Binding decisions infer the target driver from current WQ type state; stale or inconsistent WQ typing could redirect to the wrong driver.
- The file relies on `driver_find("idxd"|"dmaengine"|"user", bus)` returning already-registered drivers, so init ordering matters.
- Since the compatibility driver claims no device types, direct automatic binding through it is intentionally impossible.

## Test/build signals
- Successful module load exports `bind` and `unbind` driver attributes under the compatibility driver.
- Runtime validation is the ability to rebind named devices/WQs through those sysfs nodes without manual driver-name knowledge.
