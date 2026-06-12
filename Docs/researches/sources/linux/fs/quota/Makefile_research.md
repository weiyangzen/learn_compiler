# Research: sources/linux/fs/quota/Makefile

## Purpose
The quota Makefile maps quota Kconfig symbols to quota subsystem objects.

## Important APIs/Data Structures
It conditionally builds `dquot.o`, `quota_v1.o`, `quota_v2.o`, `quota_tree.o`, `quota.o`, `kqid.o`, and `netlink.o`.

## Control Flow
`CONFIG_QUOTA` builds core dquot support. `CONFIG_QFMT_V1` and `CONFIG_QFMT_V2` build quota format handlers. `CONFIG_QUOTA_TREE` builds generic tree-structured quota-file support. `CONFIG_QUOTACTL` builds quotactl and kernel ID helpers. `CONFIG_QUOTA_NETLINK_INTERFACE` builds netlink warning support.

## Dependencies
The Makefile depends on the quota Kconfig symbols and their dependency/select relationships, especially `QUOTA` selecting `QUOTACTL` and `QFMT_V2` selecting `QUOTA_TREE`.

## Integration Points
Object selection here is the build-side integration for quota core, userspace control, ID translation, format parsers, and notification paths.

## Risks
Wrong object selection would produce unresolved symbols between quota control, format support, and generic quota tree code. Since some symbols are tristate and some bool, module/built-in combinations need normal Kbuild handling.

## Test/Build Signals
Build matrix signals include core quota only, v1 format, v2 format with quota tree, quotactl helpers, and netlink interface combinations without missing quota symbols.
