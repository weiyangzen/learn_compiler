# Research: sources/linux/drivers/fwctl/Makefile

## Purpose
- Wires the fwctl core and provider subdirectories into kbuild.
- Builds `fwctl.o` from `main.o` and conditionally descends into bnxt, mlx5, and pds provider directories.

## Important APIs/Data Structures
- Uses `obj-$(CONFIG_FWCTL) += fwctl.o` for the framework composite object.
- Uses `fwctl-y += main.o` to define the core object list.
- Uses provider symbols to include `bnxt/`, `mlx5/`, and `pds/`.

## Control Flow
- Build-time evaluation includes the core when `CONFIG_FWCTL` is enabled.
- Provider subdirectories are evaluated only when their specific `CONFIG_FWCTL_*` symbols are enabled.
- Runtime behavior is entirely in the compiled sources.

## Dependencies
- Depends on Kconfig selecting compatible combinations of `FWCTL` and provider symbols.
- Assumes provider subdirectory Makefiles expose the expected composite objects.

## Integration Points
- Ties the central fwctl character-device framework to vendor auxiliary drivers.
- A provider directory can be enabled independently once the core framework exists.

## Risks
- Stale object or directory names would exclude a provider or break module linkage.
- Provider objects depend on exported `FWCTL` namespace symbols, so core/provider build ordering matters.

## Test/Build Signals
- Successful kbuild for core-only and all-provider configurations is the expected signal.
- Module outputs should include `fwctl`, `bnxt_fwctl`, `mlx5_fwctl`, and `pds_fwctl` when all relevant symbols are modules.
