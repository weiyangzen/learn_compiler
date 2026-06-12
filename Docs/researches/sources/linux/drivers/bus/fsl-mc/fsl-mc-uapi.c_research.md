# Research: sources/linux/drivers/bus/fsl-mc/fsl-mc-uapi.c

## Purpose
Implements the optional userspace command interface for the root `fsl-mc` DPRC. It exposes a miscdevice that accepts a constrained set of MC firmware commands, validates them for safety and privilege, and routes them through an MC portal.

## Important APIs/data structures
- `struct uapi_priv_data`: per-open state holding the chosen `fsl_mc_io` portal and backpointer to `struct fsl_mc_uapi`.
- `struct fsl_mc_cmd_desc`: whitelist entry describing accepted command IDs, masks, max payload size, token expectations, and privilege flags.
- `fsl_mc_accepted_cmds[]`: static whitelist covering selected commands across DPRC, DPNI, DPSW, DPDMUX, DPMAC, DPCI, DPAIOP, DPSECI, and generic object operations.
- `fsl_mc_command_check()`: central validator for command ID, payload padding, token presence, module ID, and `CAP_NET_ADMIN` requirements.
- `fsl_mc_uapi_send_command()`: copies a command from userspace, validates it, calls `mc_send_command()`, and copies the result back.
- `fsl_mc_uapi_create_device_file()` / `fsl_mc_uapi_remove_device_file()`: create and remove the miscdevice bound to a root MC bus.

## Control flow
- At device-file creation, the miscdevice is registered using the root DPRC device name and the root DPRC's static MC portal is cached as `static_mc_io`.
- `open()` serializes on `mc_uapi->mutex` and chooses a portal:
  - first opener receives the static portal
  - later openers allocate a dynamic DPMCP-backed portal with `fsl_mc_portal_allocate()`
- `ioctl(FSL_MC_SEND_MC_COMMAND)` calls `fsl_mc_uapi_send_command()`:
  - copy in `struct fsl_mc_command`
  - validate against the whitelist and privilege rules
  - execute through `mc_send_command()`
  - copy out the firmware-updated command buffer
- `release()` returns the static-portal flag or frees the dynamic portal, then frees per-open private data.
- Unknown ioctl numbers return `-EINVAL`.

## Dependencies
- Miscdevice and file-operation infrastructure.
- Userspace copy helpers `copy_from_user()` / `copy_to_user()`.
- `mc_send_command()` for actual firmware transport.
- Root-bus structures from `fsl-mc-private.h`, especially `struct fsl_mc_bus` and portal allocation helpers.
- Capability checks via `capable(CAP_NET_ADMIN)`.

## Integration points
- Hooks into root-DPRC bus objects created by `fsl-mc-bus.c`.
- Uses dynamic portal allocation from `mc-io.c` when the static root portal is already busy.
- Command semantics depend on the command-ID and payload definitions in `fsl-mc-private.h`.
- Exposed to user space only when `CONFIG_FSL_MC_UAPI_SUPPORT` is enabled.

## Risks
- Security hinges on the whitelist and validation logic; missing restrictions would expose powerful firmware management operations to user space.
- The garbage-after-size check assumes unused bytes must be zero; callers relying on uninitialized stack buffers will be rejected.
- Multi-open behavior depends on DPMCP resource availability; heavy concurrent use can fail if portals are exhausted.
- The whitelist is necessarily incomplete; unsupported but harmless commands are rejected with `-EACCES`.

## Test/build signals
- Build signal is the presence of `CONFIG_FSL_MC_UAPI_SUPPORT`; otherwise this functionality is stubbed out elsewhere.
- Runtime signals:
  - miscdevice registration under the root DPRC name
  - `dev_err()` logs for rejected commands, missing capabilities, or portal allocation failure
- Functional validation is successful ioctl round-trips for whitelisted commands and expected rejection of non-whitelisted or privileged operations.
