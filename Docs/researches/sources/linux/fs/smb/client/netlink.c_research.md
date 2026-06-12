# Research: sources/linux/fs/smb/client/netlink.c

## Purpose
This file registers the CIFS generic netlink family used for SMB witness notifications. It defines accepted netlink attributes, operations, multicast groups, and init/exit hooks for the family.

## Important APIs and Data Structures
- `cifs_genl_policy` describes allowed CIFS generic netlink attributes, including witness registration id, network/share names, IP address storage, notification flags, auth fields, notification type, resource state, and resource name.
- `cifs_genl_ops` registers `CIFS_GENL_CMD_SWN_NOTIFY` with `cifs_swn_notify` as the command handler.
- `cifs_genl_mcgrps` exposes the SMB witness multicast group.
- `cifs_genl_family` is the exported `struct genl_family` with name, version, max attr, policy, ops, and multicast groups.
- `cifs_genl_init()` and `cifs_genl_exit()` register/unregister the family.

## Control Flow
Module initialization calls `cifs_genl_init()`, which invokes `genl_register_family()` and logs a VFS debug message on failure. Module teardown calls `cifs_genl_exit()`, which invokes `genl_unregister_family()` and logs any unregister failure. Incoming witness notification netlink commands are validated against the policy and dispatched to `cifs_swn_notify()`.

## Dependencies
The file depends on Linux generic netlink, UAPI definitions from `uapi/linux/cifs/cifs_netlink.h`, the CIFS netlink header, CIFS debug logging, and SMB witness notification handling in `cifs_swn.h`.

## Integration Points
The exported `cifs_genl_family` can be referenced by witness registration/notification code. The multicast group allows userspace services to communicate witness-related events. The `cifs_swn_notify()` handler integrates netlink messages with CIFS session/share witness state.

## Risks
- Attribute policy must match the UAPI contract; mismatches can reject valid userspace messages or accept malformed data.
- The operation uses relaxed validation flags for compatibility, so the handler must remain robust against missing or malformed attributes.
- Registration failure disables witness netlink integration for the module.

## Test and Build Signals
- Build requires generic netlink and CIFS UAPI netlink definitions.
- Runtime tests should register/unregister the family, send valid and malformed `CIFS_GENL_CMD_SWN_NOTIFY` messages, verify multicast group visibility, and confirm witness notifications reach `cifs_swn_notify()`.
