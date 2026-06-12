# Research: sources/linux/security/smack/smack.h

## Purpose

`smack.h` is the central private header for the Smack LSM. It defines labels, per-object security blobs, access-rule structures, networking label records, mount option tokens, permission bits, shared globals, helper prototypes, and inline accessors for LSM blob offsets.

## Important APIs/Data Structures

- Label and rule structures: `smack_known`, `smack_rule`, `smack_known_list_elem`, and global known labels such as star, floor, hat, web, and invalid.
- Security blobs: `superblock_smack`, `socket_smack`, `inode_smack`, and `task_smack`.
- Network labeling records: `smk_net4addr`, optional `smk_net6addr`, and optional `smk_port_label`.
- Permission/config constants: label length limits, CIPSO defaults, ptrace modes, `MAY_TRANSMUTE`, `MAY_LOCK`, `MAY_BRINGUP`, `MAY_DELIVER`, and audit policy bits.
- Access/provisioning prototypes from `smack_access.c`, filesystem/netfilter init prototypes, shared global lists/locks, and inline blob accessors such as `smack_cred()`, `smack_inode()`, `smack_sock()`, and `smk_of_current()`.

## Control Flow

The header provides compile-time paths for IPv6 port labeling versus secmark labeling, audit-enabled versus audit-disabled helpers, key-security blobs, and append-signal semantics. Runtime code uses the inline accessors to retrieve Smack labels from generic kernel objects, then calls access helpers to evaluate policy or import labels.

## Dependencies

It depends on Linux capability, spinlock, LSM hooks, IP/IPv6, NetLabel, list/RCU list, audit, SysV message, credentials, inode, socket, superblock, and optional key structures. Kconfig symbols control significant portions of the interface.

## Integration Points

All Smack implementation files include this header. `smack_access.c` defines many declared helpers and globals. `smack_lsm.c` uses the blob accessors and security structures in LSM hooks. `smackfs.c` manipulates labels, rules, ptrace/onlycap lists, logging policy, and CIPSO settings exposed through the Smack filesystem.

## Risks

Blob offset accessors assume `smack_blob_sizes` is initialized consistently with LSM registration. Labels are shared and never modified in place, so code must compare canonical label pointers/strings safely under RCU. Configuration-dependent permission semantics, especially `MAY_DELIVER` and IPv6 labeling mode, can change runtime policy behavior. Audit helper stubs must preserve call-site buildability when audit is disabled.

## Test/Build Signals

Build signals include Smack with audit enabled/disabled, IPv6 enabled/disabled, netfilter secmark enabled/disabled, keys enabled/disabled, append-signal mode, and bring-up mode. Runtime signals include correct per-object label retrieval, label import and lookup, rule enforcement, audit data population, NetLabel population, and Smack filesystem controls.
