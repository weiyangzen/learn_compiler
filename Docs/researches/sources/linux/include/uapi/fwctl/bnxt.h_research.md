# Research: sources/linux/include/uapi/fwctl/bnxt.h

## Purpose
`bnxt.h` defines Broadcom BNXT-specific data carried by the generic fwctl interface. It identifies which firmware command paths the BNXT driver accepts for userspace firmware control.

## Important APIs/Data Structures
`enum fwctl_bnxt_commands` names BNXT command categories: inline commands, query commands, and send commands. `struct fwctl_info_bnxt` is the `FWCTL_INFO` `out_device_data` payload and contains `uctx_caps`, a capability bitmap reported by the driver.

## Control Flow
Userspace first issues generic `FWCTL_INFO`, checks that the returned device type is BNXT, then interprets `out_device_data` as `struct fwctl_info_bnxt`. The capability bitmap gates which BNXT command format userspace may send through generic `FWCTL_RPC`.

## Dependencies
The file only includes `linux/types.h` and depends on `fwctl.h` conceptually for the `FWCTL_INFO`/`FWCTL_RPC` carrier ioctls and device type selection.

## Integration Points
The BNXT fwctl driver fills this structure, while firmware-management tools use it to decide whether to query or send BNXT firmware commands.

## Risks
The header does not define the full BNXT RPC wire format, so userspace must keep command encoding synchronized with driver expectations. Misinterpreting `uctx_caps` could expose unsupported firmware operations or fail on older kernels.

## Test/Build Signals
Build coverage is mostly UAPI include compilation. Runtime signals are `FWCTL_INFO` returning BNXT device data of the expected size and negative tests that reject unsupported command capabilities.
