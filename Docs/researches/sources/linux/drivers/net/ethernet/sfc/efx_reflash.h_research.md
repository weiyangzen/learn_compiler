# Research: sources/linux/drivers/net/ethernet/sfc/efx_reflash.h

## Purpose
Declares the SFC firmware reflash entry point used by devlink flash update.

## Important APIs/Data Structures
- `efx_reflash_flash_firmware()` accepts an `efx_nic`, loaded firmware image, and netlink extack for user-visible errors.

## Control Flow
The header contains no executable logic. Flash validation, erase, write, and update completion live in `efx_reflash.c`.

## Dependencies
- Includes `net_driver.h` for `struct efx_nic`.
- Includes `<linux/firmware.h>` for `struct firmware`.
- The declared function also uses `struct netlink_ext_ack`, available from netlink/devlink includes at call sites.

## Integration Points
- Included by `efx_devlink.c` so devlink `.flash_update` can call the reflash implementation.
- Ties firmware file handling to NIC MCDI NVRAM update code.

## Risks
- The API transfers no ownership of `struct firmware`; callers must keep the firmware valid for the call duration.
- Extack should be supplied so user-facing flash failures are diagnosable.

## Test/Build Signals
- Build success verifies devlink flash call-site compatibility.
- `devlink dev flash` exercises the declared function.
