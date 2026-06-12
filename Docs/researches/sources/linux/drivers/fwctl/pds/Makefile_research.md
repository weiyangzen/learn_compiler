# Research: sources/linux/drivers/fwctl/pds/Makefile

## Purpose
- Builds the AMD/Pensando pds fwctl provider when `CONFIG_FWCTL_PDS` is enabled.
- Produces the `pds_fwctl` composite object from `main.o`.

## Important APIs/Data Structures
- `obj-$(CONFIG_FWCTL_PDS) += pds_fwctl.o` gates provider compilation.
- `pds_fwctl-y += main.o` defines the provider object list.

## Control Flow
- kbuild includes the pds provider only for enabled `FWCTL_PDS` configurations.
- Runtime behavior is delegated to the provider source.

## Dependencies
- Depends on Kconfig symbol `FWCTL_PDS`, which depends on `PDS_CORE`.
- Requires fwctl core exports and pds core headers during build.

## Integration Points
- Connects the pds auxiliary provider into the fwctl directory build.
- Keeps provider module naming aligned with `pds_fwctl`.

## Risks
- Source/object renames must update this file or provider support disappears from builds.
- Missing dependencies would surface as compile or link failures in `main.o`.

## Test/Build Signals
- `CONFIG_FWCTL_PDS=m` should build `pds_fwctl.ko`.
- Link errors against pds adminq helpers or FWCTL exports point to this build mapping or Kconfig.
