# Research: sources/linux/drivers/net/ethernet/sfc/efx_devlink.h

## Purpose
Declares SFC devlink lifecycle helpers, EF100 devlink port helpers, and SFC-specific devlink version string names.

## Important APIs/Data Structures
- Version name macros define keys for management firmware, FPGA, datapath, SoC, expansion ROM, and UEFI versions.
- `EFX_MAX_VERSION_INFO_LEN` bounds formatted version strings.
- Devlink lifecycle functions manage probe/fini locking and registration.
- EF100 PF/representor port functions set or unset `struct devlink_port` associations.

## Control Flow
The header has no executable logic. It provides shared declarations for PCI probe/remove and representor code.

## Dependencies
- Includes `net_driver.h` and `<net/devlink.h>`.
- Forward declares `struct efx_rep` when `CONFIG_SFC_SRIOV` is enabled.

## Integration Points
- Included by `efx.c` for devlink lifecycle and by EF100 representor/devlink code for port handling.
- Supplies version-name constants used by `efx_devlink.c` when populating `devlink dev info`.

## Risks
- Version key strings are part of user-visible devlink output; changing them can break scripts.
- Locking helper declarations encode paired lock/unlock behavior that callers must follow.

## Test/Build Signals
- Build success verifies prototypes and conditional representor declarations.
- `devlink dev info` output and PF/VF port registration exercise the declared surface.
