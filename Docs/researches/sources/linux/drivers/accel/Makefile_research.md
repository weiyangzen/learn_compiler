# Research: sources/linux/drivers/accel/Makefile

## Purpose
This Makefile is the kbuild dispatch point for compute acceleration drivers. It maps per-vendor configuration symbols to subdirectories, including AMD XDNA.

## Important APIs/data structures
- `obj-$(CONFIG_DRM_ACCEL_AMDXDNA) += amdxdna/`
- Equivalent `obj-$(CONFIG_...)` lines for Ethos-U, HabanaLabs, IVPU, QAIC, and Rocket.

## Control flow
Once `drivers/Makefile` descends into `drivers/accel/`, this file conditionally includes vendor subdirectories according to their config symbols. If `CONFIG_DRM_ACCEL_AMDXDNA=y/m`, the build recurses into `drivers/accel/amdxdna/`.

## Dependencies
- kbuild.
- Vendor symbols defined in the corresponding Kconfig files.

## Integration points
- Narrow bridge between the generic accel framework and vendor implementations.
- Directly hands off build control to `drivers/accel/amdxdna/Makefile` for this subset.

## Risks
- Very small file, but any symbol/directory mismatch here prevents an otherwise valid driver from building.
- Because all vendors are siblings, copy/paste mistakes are a plausible maintenance hazard.

## Test/build signals
- Successful recursion into `amdxdna/` when `CONFIG_DRM_ACCEL_AMDXDNA` is enabled is the primary build signal.
- The one-line-per-vendor structure keeps verification simple: presence and naming consistency matter more than logic.
