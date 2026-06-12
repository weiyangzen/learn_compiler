# Research: sources/linux/security/smack/smackfs.c

## Purpose

`smackfs.c` implements Smack's policy and runtime-control pseudo filesystem. It exposes files such as `load`, `load2`, `change-rule`, `access`, `cipso`, `netlabel`, `ambient`, `onlycap`, `syslog`, `ptrace`, and `relabel-self`, allowing privileged userspace to load access rules, configure network labeling, inspect policy, and tune selected Smack enforcement behavior.

## Important APIs and Data Structures

- `enum smk_inos` assigns stable pseudo-inode indices for smackfs entries.
- Global policy/network controls include `smack_net_ambient`, `smack_cipso_direct`, `smack_cipso_mapped`, `smack_syslog_label`, `smack_ptrace_rule`, `smk_net4addr_list`, `smk_net6addr_list`, and optional `smack_unconfined`.
- `struct smack_parsed_rule` stores parsed subject, object, access-enable, and access-disable fields before applying them to a rule list.
- Rule parsing and updates flow through `smk_perm_from_str()`, `smk_fill_rule()`, `smk_parse_rule()`, `smk_parse_long_rule()`, `smk_write_rules_list()`, and `smk_set_access()`.
- Seq-file helpers `smk_seq_start()`, `smk_seq_next()`, `smk_seq_stop()`, and `smk_rule_show()` provide RCU-safe policy listing.
- NetLabel/CIPSO helpers include `smk_cipso_doi()`, `smk_unlbl_ambient()`, `smk_set_cipso()`, `smk_write_net4addr()`, and `smk_write_net6addr()`.
- Label-list helpers `smk_parse_label_list()`, `smk_destroy_label_list()`, and `smk_list_swap_rcu()` maintain onlycap and relabel-self state.
- `smk_fill_super()`, `smk_fs_type`, and `init_smk_fs()` register and mount the pseudo filesystem.

## Control Flow

`init_smk_fs()` runs after Smack core initialization. If Smack was not enabled, it returns immediately. Otherwise it creates `/sys/fs/smackfs`, registers the `smackfs` filesystem, kernel-mounts it, configures initial NetLabel/CIPSO DOI and unlabeled ambient mapping, and populates NetLabel secattrs for the built-in Smack labels.

Mounting uses `smk_init_fs_context()`, `smk_get_tree()`, and `smk_fill_super()`. `smk_fill_super()` creates a static tree of smackfs files, associating each control file with a `struct file_operations` table. Most write handlers require `CAP_MAC_ADMIN`, reject partial writes, copy user input into a temporary kernel buffer, parse labels/rules, and update shared Smack state under a mutex or credential replacement.

Policy loading has fixed-width legacy paths (`load`, `load-self`) and long-label paths (`load2`, `load-self2`). Global rule writes update each subject label's rule list; self-rule writes update the current credential's per-task rules. `change-rule` can enable and disable permission bits in one operation. `revoke-subject` zeros all rules for a subject.

Network configuration writes maintain CIPSO mappings, DOI, direct/mapped levels, ambient labels, IPv4 single-label host prefixes, and IPv6 host prefixes. IPv4 host updates also configure NetLabel unlabeled static mappings unless the special CIPSO option is selected.

Transaction files `access` and `access2` parse a requested subject/object/access tuple, call `smk_access()`, and return `"1"` or `"0"` to userspace. Runtime controls such as `onlycap`, `syslog`, `ptrace`, optional `unconfined`, and `relabel-self` update shared labels or current credentials.

## Dependencies

- Smack core label/rule structures, known-label list, privilege checks, access evaluator, and NetLabel secattr population from `smack.h` and other Smack units.
- VFS pseudo-filesystem helpers: `simple_fill_super()`, `get_tree_single()`, `seq_file`, simple transactions, fs_context, and kernel mounts.
- NetLabel and CIPSO IPv4 configuration APIs.
- Audit login/session helpers for NetLabel audit metadata.
- RCU list traversal plus mutexes for writer-side synchronization.
- Config-dependent entries for `CONFIG_AUDIT`, `CONFIG_SECURITY_SMACK_BRINGUP`, and `CONFIG_IPV6`.

## Integration Points

- Called from `smack_initcall()` in `smack_lsm.c`.
- Provides the user-facing policy state consumed by Smack LSM hooks in `smack_lsm.c`, including rules, host labels, ptrace mode, syslog label, onlycap labels, ambient network label, and relabel permissions.
- The IPv4/IPv6 host-label lists configured here are read by network access checks in `smack_lsm.c`.
- CIPSO/NetLabel settings configured here affect `smack_netlbl_add()`, packet-label parsing, and unlabeled packet handling.
- The `smk_destroy_label_list()` helper is also used by credential cleanup in the main LSM file.

## Risks

- User input parsing is security sensitive. The file supports both fixed and variable formats, optional truncation to newline, special option labels, and mutable in-place tokenization.
- Many writes modify RCU-visible lists; missing synchronization or incorrect list swapping can expose stale or inconsistent policy.
- Network prefix sorting must preserve longest-prefix-first lookup semantics expected by `smack_lsm.c`.
- Some controls intentionally clear state on invalid label forms, such as `onlycap` and `unconfined`; callers must understand that behavior.
- NetLabel/CIPSO update failures can leave mixed kernel/network-labeling state if rollback paths are incomplete.
- `relabel-self` and self rules modify current credentials, so failure paths must avoid leaking temporary label lists.

## Test and Build Signals

- Build signals include successful compilation with and without `CONFIG_AUDIT`, `CONFIG_IPV6`, and `CONFIG_SECURITY_SMACK_BRINGUP`.
- Runtime signals include `/sys/fs/smackfs` creation, successful kernel mount, visible smackfs files, and no NetLabel initialization warnings.
- Policy tests should write and read back `load`, `load2`, `change-rule`, `load-self2`, `access2`, and `revoke-subject`.
- Network tests should cover `ambient`, `doi`, `direct`, `mapped`, `cipso2`, IPv4 `netlabel`, and IPv6 `ipv6host` when available.
- Control tests should cover permission rejection without `CAP_MAC_ADMIN`, partial-write rejection, onlycap replacement, ptrace mode bounds, syslog label assignment, and relabel-self credential behavior.
