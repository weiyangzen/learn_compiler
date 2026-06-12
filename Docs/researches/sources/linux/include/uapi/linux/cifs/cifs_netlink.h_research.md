# Research: sources/linux/include/uapi/linux/cifs/cifs_netlink.h

## Purpose
This header defines the CIFS generic-netlink family used for server witness notifications and related registration state.

## Important APIs/Data Structures
The generic-netlink family is named `cifs` with version `0x1`; multicast group `cifs_mcgrp_swn` is represented by `CIFS_GENL_MCGRP_SWN`. Attribute enums cover SWN registration ID, network/share names, IP addresses, notification targets, Kerberos auth, credentials, domain, notification type, resource state, and resource name. Commands include register, unregister, and notify.

## Control Flow
Userspace or kernel clients exchange generic-netlink messages to register or unregister for CIFS witness notifications, then notification messages carry resource or move/IP-change events with typed attributes.

## Dependencies
This header is standalone at the preprocessor level but assumes generic-netlink attribute and command handling in users.

## Integration Points
It integrates CIFS client code, SMB witness/SWN consumers, clustered file-server failover handling, and netlink monitoring tools.

## Risks
Attribute ordering is ABI and must be append-only. Credential-bearing attributes require careful handling. Notification type and resource-state mismatches can cause failover clients to make incorrect availability decisions.

## Test/Build Signals
Build signals are userspace and kernel netlink code compiling against the enum max constants. Runtime signals include successful SWN registration, multicast notification delivery, and correct interpretation of resource-change, client-move, share-move, and IP-change messages.
