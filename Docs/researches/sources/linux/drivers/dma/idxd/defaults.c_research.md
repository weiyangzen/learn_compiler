# Research: sources/linux/drivers/dma/idxd/defaults.c

## Purpose
This file provides the IAA/`IAX` default-configuration policy used after probing configurable devices. It seeds a minimal single-workqueue, single-engine kernel configuration suitable for crypto use.

## Important APIs/data structures
- Sole public helper: `idxd_load_iaa_device_defaults(struct idxd_device *idxd)`.
- Operates on `struct idxd_device`, `struct idxd_wq`, `struct idxd_group`, and `struct idxd_engine` from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Control flow
- If the device is not configurable, the function is a no-op.
- It rejects changes unless WQ0 is still disabled.
- For configurable IAA devices, it sets WQ0 to dedicated kernel mode with:
  - threshold `0`
  - size equal to the full WQ space
  - priority `10`
  - name `"iaa_crypto"`
  - driver name `"crypto"`
  - group 0 assignment
- It also assigns engine 0 to group 0 and updates group engine/WQ counts.

## Dependencies
- Invoked through the `load_device_defaults` callback field in the `idxd_driver_data` table in [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c).
- Uses the common type/flag definitions in [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Integration points
- This file is specific to `IDXD_TYPE_IAX` devices; DSA devices have no analogous default loader in this set.
- The chosen `driver_name` implies later binding to an out-of-tree or separate in-tree crypto-oriented subdriver rather than `dmaengine` or `user`.

## Risks
- The policy assumes group 0, WQ0, and engine 0 exist and are the desired defaults.
- It mutates only one WQ and one engine, so more complex multi-engine/multi-WQ IAA deployments still need explicit reconfiguration.
- It returns `-EPERM` if WQ0 is already enabled, which protects state integrity but makes default loading order-sensitive.

## Test/build signals
- Successful invocation from probe is silent except for warning paths in [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c).
- On a configurable IAA device, later sysfs state should show the seeded `iaa_crypto`/`crypto` naming and group assignment.
